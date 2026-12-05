# Build prompt: Fleet engine + campaigns (Java 25, Gradle)

> Paste everything below into Claude Code, started in an empty working folder. It builds two repositories: `fleet-engine` (restricted access) and `fleet-campaigns` (open contribution).

---

## Context

You are building a "software factory" for fleet-wide code changes across 100+ Java repositories at a bank. A Java CLI (the **engine**) runs **campaigns**. For each repo in scope, a campaign clones it, checks that it is eligible, has a Claude agent make a change in a verified loop, and opens a **draft PR** for human review.

The first campaign is **golden-pr**: one PR per repo that
- moves every dependency and plugin to its latest patch or minor version,
- fixes as many CVEs as possible without a major upgrade,
- never touches frozen dependencies (Spring Boot, Hibernate, Jakarta EE),
- builds and tests green before a human sees it.

The engine is a **harness**: deterministic Java code around the agent. It decides what the agent may do, checks what it did, keeps it within budget, records every decision, and decides when a human takes over. The agent does the creative work. The harness owns correctness and every side effect visible to others.

## Non-negotiable design rules

1. **Agents propose, verifiers decide.** A stage is done when deterministic checks pass, never because the agent says so.
2. **Agents change files and commit locally. Only the engine pushes and opens PRs.**
3. **Policy lives in code as well as in prompts.** "No major bumps" and "frozen dependencies" are stated in the prompt *and* enforced by a verifier.
4. **Everything is bounded:** iterations, agent turns, cost, wall time, and a timeout per stage.
5. **Everything is recorded:** one JSONL event log and one results JSON per run.
6. **Campaigns are data only.** No code in the campaigns repo. Every campaign runs the same fixed stages.
7. **Campaigns may narrow engine limits but never widen them** (tool allowlist, budgets, draft PRs).

## Technical constraints

- Java 25, Gradle (Kotlin DSL), version catalog in `gradle/libs.versions.toml`, foojay toolchain resolver plugin.
- Dependencies: Jackson (databind, annotations, jsr310), SnakeYAML, JUnit 5. `harness-core` must have **no** dependencies.
- Use modern Java where it helps: records for all data passed between stages and for config, sealed interfaces for outcomes and events, pattern-matching `switch`, virtual threads for concurrency.
- The agent is the engineer's own installed, logged-in `claude` CLI in headless mode (`claude -p ... --output-format json`). Do **not** use an SDK or handle API keys. Claude does **not** run inside Docker.
- The engine runs directly on engineers' machines as a Java application (Gradle `application` plugin, `installDist`/`distZip`). There is no separate kit or launcher repo.
- Works on macOS and Linux; on Windows, run commands through `cmd /c`.

---

## Repo 1: `fleet-engine`

### Modules

| Module | Purpose |
|---|---|
| `harness-core` | The generic harness. No dependencies. |
| `harness-claude` | `ClaudeCliAgentRunner`: the only code that talks to a model. |
| `factory-pipeline` | The fixed four-stage pipeline, campaign config model, `CampaignValidator`, `EngineRules`, engine version, skills, bundled engine skills. |
| `factory-cli` | The `factory` command and the release zip. |

### `harness-core` (package `com.softwarefactory.harness`)

- `WorkItem` (`id()`); `campaign.RepoRef(id, cloneUrl) implements WorkItem`. `RepoRef.parse(line, gitHost)` accepts `org/name`, a git URL, or a local path (for tests). Add `slug()` for folder names.
- `StageKind { DETERMINISTIC, AGENTIC }`.
- `Stage<I,O>`: `name()`, `kind()`, `StageResult<O> run(I input, StageContext ctx) throws Exception`.
- `StageResult<O>`: sealed, with records `Passed(output)`, `Failed(reason)`, `HandOff(reason)` (a human must take over) and `Skipped(reason)`. Provide `label()`, `detail()`, and `retype()` for non-passed results.
- `StageContext(runId, itemId, workspace, BudgetTracker budget, EventSink events, boolean dryRun)`, with an `emit` method.
- `Budget(maxAgentTurns, maxCostUsd, maxWallMinutes)` with defaults (120, 15.0, 120). `BudgetTracker` is thread-safe: `record(turns, cost)`, `remainingTurns()`, `exhausted()`, `reason()`.
- `Gate<T>` (`name()`, `check(value, ctx)`, factory `Gate.of(name, lambda)`); `GateResult(passed, detail)`.
- `HarnessPolicy<I,O>(preGates, postGates, timeout, maxAttempts)`, created with a builder.
- `HarnessedStage<I,O> implements Stage<I,O>` wraps any stage. In order it does:
  1. resume from checkpoint if one exists;
  2. pre-gates (a failure means Skipped);
  3. for agentic stages, a budget check (exhausted means HandOff);
  4. run the stage on a virtual thread with a timeout (cancel on timeout);
  5. retry Failed results and failing post-gates up to `maxAttempts`;
  6. save a checkpoint on Passed;
  7. emit events throughout.
- `Pipeline<I,O>`: a type-safe chain built with `Pipeline.start(a).then(b)`. `run()` stops at the first result that isn't Passed and returns `Outcome(lastStage, result)`.
- `PipelineRunner<I extends WorkItem>`: fans out over items, one virtual thread each, capped by a `Semaphore(parallel)`. Returns a `RunReport` of `ItemOutcome(itemId, lastStage, status, detail, output, took, agentTurns, costUsd)`.
- `events.HarnessEvent`: sealed, with records `StageStarted`, `StageFinished`, `GateChecked`, `AgentTurn(iteration, success, turns, costUsd, sessionId)`, `CheckpointResumed` and `Note(message)`. `EventSink` provides `none()` and `all(...)`.
- `process.Shell`: run a command or `sh -c` line with a timeout, merged output, and a forced kill on timeout or interrupt. `ShellResult(exitCode, output, timedOut)` with `ok()` and `tail(n)`.
- `checkpoint.CheckpointStore`: `load(itemId, stage, type)`, `save(...)`, `none()`.
- `agent.AgentRequest(stage, prompt, workdir, allowedTools, maxTurns, appendSystemPrompt, timeout, resumeSessionId)`, with `continueWith(sessionId, prompt)` and `withMaxTurns`.
- `agent.AgentResponse(success, text, turns, costUsd, sessionId, error)`.
- `agent.AgentRunner` interface; `agent.ScriptedAgentRunner`, a fake that runs scripted actions against the working copy, for tests and `--agent scripted`.
- `agent.Verifier` (`name()`, `verify(workdir, ctx)`) and `Verification(passed, feedback)`. Feedback is written for the agent to act on.
- `agent.AgentLoop(runner, maxIterations)`: run the agent, run the verifiers in order, and on the first failure resume the **same session** with that failure as feedback. Repeat until all verifiers pass (`CONVERGED`), the iteration cap is hit (`NOT_CONVERGED`) or the budget runs out (`BUDGET_EXHAUSTED`). Record turns and cost, and emit `AgentTurn` and `GateChecked` events.

### `harness-claude`

`ClaudeCliAgentRunner(binary, permissionMode, model)` builds:
`claude -p <prompt> --output-format json --max-turns N --permission-mode acceptEdits [--allowedTools a,b] [--append-system-prompt ..] [--resume id] [--model ..]`

It runs the command in the workdir with the request's timeout and parses `result`, `is_error`, `subtype`, `num_turns`, `total_cost_usd` and `session_id`. Missing or invalid JSON becomes a failure response containing the output tail.

### `factory-pipeline` (package `com.softwarefactory.pipeline`)

**Campaign config (`config/`).** This is a record tree and is the schema. Load it strictly: SnakeYAML parses into a Map, then Jackson converts it with `FAIL_ON_UNKNOWN_PROPERTIES`. Defaults are set in the compact constructors.
- `CampaignSpec(name, description, owner, engineVersion, repos="repos.txt", gitHost="github.com", parallel=2, Budget budget, Stages stages)`.
- `Stages(scope, prereq, @JsonProperty("plan-execute") planExecute, publish)`, with `NAMES` = scope, prereq, plan-execute, publish. Scope and prereq default to empty configs. plan-execute and publish are required.
- `Scope(baseBranch="main")`.
- `Prereq(requiredFiles=[], buildCommand=null, buildTimeoutMinutes=30)`. A null `buildCommand` is derived from the build tool: `./gradlew build`, or `./mvnw -B verify`/`mvn -B verify`.
- `PlanExecute(prompt, maxIterations=3, maxTurnsPerIteration=40, agentTimeoutMinutes=45, allowedTools=null, Policy policy)`.
- `Policy(forbidMajorBumps=true, frozen=[])`.
- `Publish(prompt, prTitle, prSections=[Summary, Changes, Test evidence], draft=true, branchPrefix)`. `branchPrefix` defaults to the campaign name. `prTitle` defaults to `chore: <name> {{date}}`.
- `CampaignLoader.load(dir)` throws `CampaignException` with messages a contributor can act on. For an unknown field, the message names the field, its parent and the allowed fields. Under `stages`, it adds: "Stages are fixed; open a Stage request on the engine repo to add one." `CampaignLoader.repos(dir, spec)` ignores blank lines and `#` comments.

**`EngineRules`.** Everything campaigns can't change:
- `EXECUTE_TOOLS`: Read, Edit, Write, Glob, Grep, Skill, `Bash(./gradlew:*)`, `Bash(gradle:*)`, `Bash(./mvnw:*)`, `Bash(mvn:*)`, and `Bash(git status|diff|log|show|add|commit:*)`. There is no push.
- `PUBLISH_TOOLS`: Read, Write, Glob, Grep, Skill, `Bash(git diff|log|show:*)`.
- `BUILD_FILES`: `*.gradle`, `*.gradle.kts`, `*.versions.toml`, `*gradle.properties`, `*pom.xml`.
- Ceilings: 300 agent turns, $50, 480 minutes, 5 iterations, parallel 15.
- `PLACEHOLDERS`:
  - plan-execute: repo, baseBranch, buildCommand, buildTool, frozen
  - publish: repo, branch, baseBranch, baseSha, bodyFile, sections, files
  - prTitle: date
- `PR_BODY_FILE = ".factory/PR_BODY.md"`.

**`EngineVersion`.**
- `current()` reads `Implementation-Version` from the jar manifest and falls back to `0.0.0-dev`.
- `check(range, actual)` accepts only caret ranges matching `^[1-9]\d*(\.\d+)?`:
  - `^1` matches any 1.x.
  - `^1.4` means a minor version of 4 or more within major 1.
  - Dev builds skip the check, and the caller reports a warning.

**`CampaignValidator.validate(dir, engineVersion)`** returns `Result(spec, repoCount, errors, warnings)` and checks:
- the campaign loads;
- `name` matches `[a-z0-9][a-z0-9-]{1,40}` and equals the folder name;
- `description` has at least 10 characters;
- `owner` matches `@org/team`;
- `engineVersion` satisfies the engine;
- the repos file exists, isn't empty, has only `org/name` lines and no duplicates;
- `parallel` and the budget are within the ceilings;
- plan-execute and publish are present, and their prompt files exist inside the campaign folder;
- every placeholder in the prompts and `prTitle` is allowed for that stage;
- `maxIterations` is within the limit;
- `allowedTools` is a subset of `EXECUTE_TOOLS`;
- `draft` is true (pilot rule);
- `branchPrefix` has a valid format;
- each `skills/<dir>` has a `SKILL.md` whose frontmatter `name` equals the folder name and whose `description` is present, and no campaign skill has the same name as an engine skill.

**Skills (`skills/`).**
- `Skill(name, description, Origin{ENGINE,CAMPAIGN}, files)` and `Skill.frontmatter(md)`.
- `SkillLibrary.engineSkills()` reads `engine-skills/index.txt` from the classpath. Each line is a relative file path, such as `atomic-commit/SKILL.md`.
- `SkillLibrary.campaignSkills(campaignDir)` loads skills from the campaign folder.
- `SkillLibrary.merge(engine, campaign)` throws on a name clash.
- `SkillInstaller.install(repo)` writes each skill to `.claude/skills/<name>/` in the clone and adds `/.claude/skills/<name>/` to `.git/info/exclude`, so skills never reach a commit. It refuses paths that escape the skill folder. If the target repo already tracks that path (check with `git ls-files`), it keeps the repo's copy and returns a note.
- Bundle one engine skill, `atomic-commit`:
  - one logical change per commit, and every commit builds;
  - `git add <paths>`, never `-A` or `.`, and never commit `.claude/` or `.factory/`;
  - conventional messages under 72 characters, e.g. `build(deps): bump jackson 2.17.1 -> 2.17.3`, with CVE IDs in the body;
  - never amend, rebase, reset or push.

**Stages (`stages/`, models in `model/`).**
- `ScopeStage` (deterministic):
  - clone, or fetch if already cloned, into `<workspace>/<slug>`;
  - `checkout -B base origin/base`, `reset --hard`, `clean -fd`;
  - add `/.factory/` to `.git/info/exclude`;
  - output `ScopedRepo(repoId, dir, BuildTool, baseSha)`.
- `PrereqStage` (deterministic):
  - Skipped if required files are missing;
  - run the build command; Skipped with the output tail if the baseline is red ("fix the base branch first");
  - output `AssessedRepo(scoped, buildCommand, baselineSeconds)`.
- `PlanExecuteStage` (agentic):
  - `checkout -B <branchPrefix>/<date> <baseSha>`, install skills (log notes as `Note` events), render the prompt;
  - allowed tools are the campaign list plus `Skill`, or the engine list if the campaign sets none;
  - verifiers, in order:
    1. `HistoryVerifier`: still on the branch, and baseSha is an ancestor of HEAD.
    2. `DiffNotEmptyVerifier`: there is a diff against baseSha, committed or not.
    3. `DependencyPolicyVerifier(baseSha, frozen, forbidMajorBumps, BUILD_FILES)`: compares `git diff -U0 <baseSha> -- <build files>` against the working tree. Frozen coordinates appearing on added lines are violations. A paired removed/added line whose first `major.minor` number goes up is a major bump. Feedback tells the agent to revert the change and leave it for a human.
    4. `BuildVerifier`: runs the build and returns the last 40 lines on failure.
  - on `CONVERGED`, commit anything left uncommitted as `chore: remaining changes from <prefix>`, using optional identity flags from `PipelineOptions(commitName, commitEmail)`. Output `ChangeSet(assessed, branch, headSha, filesChanged, commits, iterations, agentSummary)`;
  - `NOT_CONVERGED` means Failed, with the last check result;
  - `BUDGET_EXHAUSTED` means HandOff, with the branch and folder left for a human.
- `PublishStage` (agentic + engine):
  - install skills;
  - the agent writes `PR_BODY_FILE`, and `PrBodyVerifier` requires every `## <section>` (2 iterations, `PUBLISH_TOOLS`);
  - if the body is incomplete, HandOff;
  - in a dry run, stop there and pass;
  - otherwise `git push --force-with-lease -u origin <branch>`, then `gh pr create --base --head --title --body-file`, adding `--draft` when `draft` is true;
  - output `PullRequest(repoId, branch, url, draft, bodyFile)`.

**`StandardPipeline.build(spec, campaignDir, agent, checkpoints, options)`.** Wrap each stage in a `HarnessedStage` with this policy:

| Stage | Policy |
|---|---|
| scope | timeout 10m, 2 attempts |
| prereq | pre-gate `build-tool-known` (Gradle/Maven detected, or `buildCommand` set); timeout = build timeout + 5m |
| plan-execute | post-gate `committed`; timeout = iterations × (agent timeout + build timeout) |
| publish | timeout 25m |

### `factory-cli`

Commands:
```
factory validate --campaign DIR
factory run      --campaign DIR [--repo org/name] [--parallel N] [--dry-run] [--fresh] [--agent claude|scripted] [--model M] [--workspace DIR]
factory skills   [--campaign DIR]
factory doctor
factory version
```
- `run` validates first and refuses to start a campaign that fails validation.
- Defaults come from `FLEET_CAMPAIGN` and `FLEET_WORKSPACE` (`~/.fleet/runs`). Git identity comes from `FLEET_GIT_NAME` and `FLEET_GIT_EMAIL`.
- Output goes under `~/.fleet/runs/<campaign>/`: `repos/`, `checkpoints/<repo>/<stage>.json`, `runs/<runId>.events.jsonl` and `runs/<runId>.results.json` (including the engine version).
- `ConsoleEventSink` prints short ✔/✖ progress lines. A summary table ends each run. The exit code is 1 if any repo Failed.
- `validate` prints each error and warning, then `✔ <name>: N repos, stages [...], engine X ok` or a ✖ line.
- `doctor` checks that `claude`, `git`, `gh auth` and `java` are available.

### Build and release

- `gradle.properties`: `version=1.0.0`, `javaVersion=25`. Every jar's manifest gets `Implementation-Version`.
- The application is named `factory`, with `applicationDefaultJvmArgs = -Dstdout.encoding=UTF-8 -Dstderr.encoding=UTF-8`.
- `distZip` produces `factory-engine-v<version>.zip`, laid out as `factory/bin/factory` and `factory/lib/*.jar`. Rewrite the root folder with `eachFile` and set `distributionBaseName` to `factory`.
- `.github/workflows/ci.yml` runs `./gradlew build` on pull requests and on pushes to main.
- `.github/workflows/release.yml` runs on a `v*.*.*` tag. It checks that the tag equals the `gradle.properties` version, runs `build` and `distZip`, unzips the result and asserts that `factory version` matches, runs `factory skills`, then `gh release create` with the zip.
- README: modules, commands, the campaign contract, the versioning policy, who does what, how to add an engine skill or a stage, and known limits.

**Versioning policy (put it in the README):**
- Patch releases contain fixes only.
- Minor releases contain additions only, such as a new optional field, placeholder, engine skill or verifier. Every existing campaign must still validate.
- Major releases cover anything that could make an existing campaign fail validation or behave differently.

### Tests (JUnit 5, real temporary git repos, `ScriptedAgentRunner` instead of Claude)

- **Pipeline:** passes outputs between stages, and stops at the first stage that doesn't pass.
- **HarnessedStage:** retries until a post-gate passes, a failing pre-gate means Skipped without running the stage, a slow stage times out, and an agentic stage with a spent budget means HandOff.
- **AgentLoop:** feeds verifier feedback back into the same session until it passes, and stops at the iteration cap.
- **EngineVersion:** `^1` versus 1.0.0, 1.9.3 and 2.0.0; `^1.4` versus 1.3.9, 1.4.0 and 1.12.1; anything other than a caret range is rejected.
- **CampaignValidator:** a valid campaign passes. Each of these is rejected: an unknown stage (with the Stage request hint), an engine major mismatch, an unknown placeholder, widening tools with `Bash(git push:*)`, `draft: false`, a campaign skill named `atomic-commit`, and a name that doesn't match the folder.
- **StandardPipeline end to end** (the build command is `sh check.sh`):
  - The agent commits one bump and leaves a second uncommitted. Result: 2 commits on the branch, only `build.gradle` changed, a clean working tree, and both engine and campaign skills were present while the agent ran but never committed.
  - The target repo tracks its own `.claude/skills/atomic-commit`. It is left untouched and nothing extra is committed.
  - A major bump is sent back and never published.
  - An agent that switches branch fails on `history-intact`.

---

## Repo 2: `fleet-campaigns` (data only, open contribution)

```
fleet-campaigns/
  README.md  CONTRIBUTING.md  ENGINE.md  CODEOWNERS  .gitignore
  schema/campaign.schema.json           # JSON Schema of the 1.x format, for editor autocompletion
  templates/campaign/                   # campaign.yaml, repos.txt, prompts/plan-execute.md, prompts/publish.md, skills/.gitkeep, README.md (with CHANGE-ME markers)
  campaigns/golden-pr/                  # first real campaign
    campaign.yaml  repos.txt  README.md
    prompts/plan-execute.md  prompts/publish.md
    skills/dependency-upgrade-playbook/SKILL.md
  scripts/new-campaign.sh               # copy the template into campaigns/<name>
  scripts/validate.sh                   # pre-checks, then the newest matching engine's `factory validate`
  .claude/skills/validate-campaign/SKILL.md
  .github/workflows/validate.yml
  .github/ISSUE_TEMPLATE/stage-request.md
  .github/pull_request_template.md
```

**golden-pr `campaign.yaml`:**
- owner `@your-org/sre-fleet`; `engineVersion: "^1"`;
- budget 120 turns / $15 / 120 minutes; `parallel: 2`;
- scope: `baseBranch: main`; prereq: `buildTimeoutMinutes: 30`;
- plan-execute: `maxIterations: 3`, `maxTurnsPerIteration: 40`, `agentTimeoutMinutes: 45`, policy `forbidMajorBumps: true`, frozen `org.springframework.boot`, `org.hibernate`, `jakarta.`;
- publish: `prTitle: "chore(deps): golden PR {{date}}"`, sections Summary, Upgrades, Vulnerabilities fixed, Held back, Test evidence, `branchPrefix: golden-pr`, `draft: true`.

The plan-execute prompt states the goal and the hard rules, and tells the agent to follow the `dependency-upgrade-playbook` skill:
1. Find where versions are defined before editing.
2. Prefer upgrading a BOM over individual versions.
3. Upgrade in small groups and build after each.
4. If a group breaks the build, revert it and list it as held back.
5. Hold back any CVE fix that needs a major version.
6. Don't add overrides or exclusions just to silence a scanner.

The publish prompt gets the agent to write the body with exactly those sections, claiming nothing that isn't in the diff.

**`scripts/validate.sh [--offline] [--require-engine] [dirs...]`** (bash plus `yq`; works with mikefarah v4 or the Python jq wrapper, so use `yq -r` with jq-compatible expressions only).
- Pre-checks:
  - files present; valid YAML; no `CHANGE-ME` text left;
  - only known top-level keys, and required keys present;
  - name equals the folder name; owner format;
  - caret `engineVersion`;
  - repos in `org/name` format, not empty, no duplicates;
  - only the four stage names; `draft: true`;
  - prompt files exist; placeholders are allowed for their stage;
  - each skill folder has a `SKILL.md` whose name matches its folder and which has a description.
- Then find an engine in this order: `$FACTORY_BIN`; `factory` on PATH; the newest `vN.*` release of `$ENGINE_REPO` that satisfies the range, via `gh release download factory-engine-<tag>.zip`, cached in `~/.fleet/engines/<tag>`. Run `factory validate --campaign <dir>` with it.
- If no engine is found, warn locally, but fail with `--require-engine`.

**`validate-campaign` skill:** run the script; never use `--offline` to hide a failing engine check. Explain each ✖ with its fix, using a table of common failures. Then review what scripts can't check:
- the prompt has one clear goal and doesn't contradict the policy;
- the prompts don't ask the agent to push, open PRs, rewrite history or change CI or credentials (local commits are fine);
- no secrets or internal hostnames;
- campaign skills hold campaign-specific knowledge only;
- the scope matches the README; the budget is proportionate.

Report in this shape: `Campaign / Engine checked / Verdict: READY | NOT READY`, then "Must fix" and "Worth a look".

**`ENGINE.md`** documents:
- the caret versioning table;
- the fixed stages (what the engine does in each, and what a campaign configures);
- the placeholders per stage;
- skills layering (engine skills first, campaign skills added on top, name clashes rejected, never committed, a repo's own tracked skill kept; `factory skills` lists them);
- defaults;
- the guardrails campaigns can't change.

**CI (`validate.yml`)** runs on pull requests (only the changed campaigns, or all of them if shared files changed), on pushes to main, weekly (to catch campaigns a new engine release rejects) and on manual dispatch. It uses Java 25 and runs `scripts/validate.sh --require-engine` with `GH_TOKEN: secrets.FLEET_ENGINE_READ_TOKEN` and `ENGINE_REPO`.

**CODEOWNERS:** `@your-org/fleet-maintainers` own everything, with the owning team added per campaign. **CONTRIBUTING:**
- one campaign = one folder = one owning team;
- data only;
- start with a few repos;
- prompts describe the goal and the rules, not git mechanics;
- generic practices belong in engine skills;
- no secrets;
- validation must pass with the engine check;
- changes to `engineVersion`, budget or policy need the fleet maintainers.

---

## Acceptance criteria

1. In `fleet-engine`, `./gradlew build` passes on JDK 25 with all tests green.
2. `./gradlew :factory-cli:distZip` produces `factory-engine-v1.0.0.zip`. Once unzipped, `factory/bin/factory version` prints `1.0.0`, and `factory skills` lists `atomic-commit`.
3. In `fleet-campaigns`, with `FACTORY_BIN` pointing to that engine, `scripts/validate.sh --require-engine` reports `✔ all campaigns valid`.
4. A copy of golden-pr with an extra stage, `draft: false`, `engineVersion: ">=1.4"`, a `{{repoName}}` placeholder, a repo line without an org, and a skill folder without `SKILL.md` fails the pre-checks, with one clear message per problem.
5. `factory run --campaign <golden-pr copy pointing at a local test repo> --agent scripted --dry-run --workspace /tmp/ws` runs end to end and writes the events and results files. A second run resumes scope and prereq from checkpoints.

## Working style

- Build `harness-core` first, with its tests, then `harness-claude`, `factory-pipeline`, `factory-cli`, and finally the campaigns repo.
- Run the tests after each module. Don't move on with failures.
- Keep stage classes unaware of retries and timeouts; that belongs to `HarnessedStage`.
- Use placeholders (`your-org`, team names) and don't invent internal hostnames.
- At the end, summarise what was built, what was verified, and anything that could not be verified.
