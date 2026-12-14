# Test plan

## Strategy
- **Static:** actionlint (with shellcheck) checks the workflows in CI on every pull request.
- **Integration:** real runs on `Treedome-Technologies/scratch`, whose caller is pinned to the commit under test: a test pull request that passes, then one that fails a check.
- **Local:** the report-writing step runs against sample data, including hostile job and file names.
- **Review:** properties that can't be triggered safely, such as runs from forks or Dependabot, are checked by reading the workflow.

## Test cases
Sections match [requirements.md](requirements.md).

### 2. Functional requirements
| Requirement | Test | Kind |
|---|---|---|
| REQ-001 | Test PR on scratch: SquidBot's comment lists every `ci` job and its result | Integration |
| REQ-002 | Same run: K.R.A.B.S.'s comment shows runner minutes | Integration |
| REQ-003 | Test PR that changes `requirements-dev.txt`: K.R.A.B.S. lists it | Integration |
| REQ-004 | Test PR on scratch: Sheldon's comment shows the CodeQL result; local run with sample annotations lists each alert. Review: only `github-advanced-security`'s check run is read | Integration, local, review |
| REQ-005 | Local run with no finished check run: the report says CodeQL hadn't finished | Local |
| REQ-006 | Local run with a sample dependency diff: added vulnerable dependencies are listed, removed ones aren't, and a malformed advisory ID isn't linked | Local |
| REQ-007 | Local runs with the secret scan job passing and failing: the report shows each result | Local |
| REQ-008 | Local runs with and without changed workflow files (including hostile file names): Karen lists exactly the matching files, or says none. Test PR on scratch: Karen's comment appears | Local, integration |
| REQ-009 | Local runs with a passing and a failing fuzz job (including a `standards / fuzz` name and a hostile job name): Pat-Tron's report lists each fuzz job and its result | Local |
| REQ-010 | Local run with no fuzz job, and one with only a look-alike name such as `fuzzy-search`: no report is written and no token is minted | Local, review |
| REQ-011 | Local runs for each outcome: each report ends with a line from that outcome's list. Review: the lines are fixed text | Local, review |
| REQ-012 | Review: each closing line matches its episode's transcript on the SpongeBob wiki, apart from trims, and is spoken by that bot's character | Review |
| REQ-013 | Test PR by the organization owner or a bot: no welcome. Review: the welcome is gated on `FIRST_TIME_CONTRIBUTOR` or `FIRST_TIMER` (a real first-timer needs a second account) | Integration, review |
| REQ-014 | Push a second commit to the test PR: each bot's comment is edited, no new one | Integration |
| REQ-015 | Review: the job's `if:` allows only success, failure and timed_out | Review |
| REQ-016 | Review: the job's `if:` excludes `dependabot[bot]` | Review |
| REQ-017 | Push to a branch with no open PR: the run finds none and posts nothing | Integration |
| REQ-018 | Dispatch each action on scratch: the item appears under the bot's name | Integration |
| REQ-019 | The same runs: the job summary shows each item's URL | Integration |
| REQ-020 | Review: bot-actions posts read in the voice of the bot's profile entry | Review |

### 3. Non-functional requirements
| Requirement | Test | Kind |
|---|---|---|
| REQ-021 | Review: no `actions/checkout` or execution of PR files | Review |
| REQ-022 | actionlint's expression-injection check in CI | Static |
| REQ-023 | Local run with hostile job and file names: mentions, links, HTML and URLs come out inert | Local |
| REQ-024 | Review: every mint step, in both workflows, sets `repositories` to one repo and only the permissions its report or action needs | Review |
| REQ-025 | Review: the reports job's `permissions` block | Review |
| REQ-026 | Review: no AI step or credential | Review |
| REQ-027 | Review: every `uses:` pins a full SHA | Review |
| REQ-028 | Review: the actor check runs before any mint step (a negative run needs a second account) | Review |
| REQ-029 | Dispatch with `repo=../x`, and a `review` with `number=abc`: each run fails before minting | Integration |
| REQ-030 | Review: `event=COMMENT` is the only event sent to the reviews endpoint | Review |
| REQ-031 | CodeQL's excessive-secrets-exposure check on every pull request (no alerts) | Static |
| REQ-032 | Test PR: a failing report run leaves the `ci` result unchanged | Integration |
| REQ-033 | Review: `timeout-minutes: 15` | Review |
| REQ-034 | Review of every change: the shared workflow's path is unchanged | Review |
| REQ-035 | Adding the caller file to scratch is the only setup the tests need | Integration |
