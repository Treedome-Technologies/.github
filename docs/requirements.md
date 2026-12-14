# Requirements

Keywords: **SHALL** (mandatory), **SHALL NOT** (prohibited), **SHOULD** / **SHOULD NOT** (recommended / discouraged), and **MAY** (optional), as in RFC 2119 and RFC 8174. They're normative only in uppercase; text without one is context, not a requirement.

Each row holds one requirement with one keyword, so it can be tested on its own. IDs run in reading order. Until the first release, renumber them to keep that order and update every citation; from the first release on they're permanent: never reuse or renumber them, and mark a dropped requirement "Removed" instead of deleting its row.

## 1. Scope
- **Purpose:** organization-level files and bot workflows for Treedome Technologies: the "Meet the team" profile, the owner-run bot actions, and a shared workflow that posts the bots' scripted reports on pull requests.
- **Users:** visitors to the organization page; contributors whose pull requests get reports; the organization owner, who runs the bot actions and maintains everything here.
- **Out of scope:** running AI. Bot actions post text the owner's own session wrote; nothing here runs AI.

## 2. Functional requirements

### 2.1 Automatic bot reports
*As a contributor, I want quick feedback from the team on my pull request, so I know where it stands.*

| ID | Requirement | Notes |
|---|---|---|
| REQ-001 | After a pull request's `ci` run finishes, SquidBot SHALL post a report listing each CI job with its result. | |
| REQ-002 | After a pull request's `ci` run finishes, K.R.A.B.S. SHALL post a report with the run's runner minutes, rounded up per job. | |
| REQ-003 | K.R.A.B.S.'s report SHALL list the dependency files the pull request changes. | |
| REQ-004 | After a pull request's `ci` run finishes, Sheldon J. Planktron SHALL post a report listing the new alerts in the `CodeQL` check run that GitHub's code scanning app created for the run's head commit. | That check run lists only the alerts the pull request adds; a check run from any other app is ignored |
| REQ-005 | Sheldon's report SHALL wait up to 10 minutes for that check run to finish, and SHALL say so when it hasn't. | CodeQL runs beside `ci` |
| REQ-006 | Sheldon's report SHALL list each dependency the pull request adds that has a known vulnerability, with its severity and advisory. | GitHub's dependency diff |
| REQ-007 | Sheldon's report SHALL show the result of the CI run's secret scan job. | |
| REQ-008 | After a pull request's `ci` run finishes, Karen The Computer Wife SHALL post a report listing the workflow and CI configuration files the pull request changes. | Files under `.github/workflows/` or `.github/actions/`, Dependabot's config, and any `action.yml` |
| REQ-009 | When a pull request's `ci` run has a fuzz job, Pat-Tron Wildcard SHALL post a report with each fuzz job's result. | A job whose name, or its last part after `/ `, is `fuzz` or starts with `fuzz-`, `fuzz_`, `fuzz ` or `fuzzing` |
| REQ-010 | Pat-Tron SHALL NOT post a report when the run has no fuzz job. | Most repos don't fuzz, so an empty report would be noise |
| REQ-011 | Each automatic report except SpongeBot's welcome SHOULD end with a line in its bot's voice, picked by the run ID from a fixed list for the report's outcome. | Fixed text only, nothing from the pull request; covers reports added later |
| REQ-012 | Each closing line SHOULD be a line spoken in *SpongeBob SquarePants* by the character its bot is based on, word for word as in the SpongeBob wiki's episode transcripts, apart from trims. | A bot's character is the one its name and profile entry are based on, so this covers bots added later |
| REQ-013 | SpongeBot SHALL post a welcome checklist only when the pull request's author is a first-time contributor. | |
| REQ-014 | Each bot SHALL keep one report comment per pull request and update it on later runs instead of adding another. | |
| REQ-015 | The workflow SHALL report only on runs that finished with success, failure or a timeout. | Cancelled and waiting runs have no results |
| REQ-016 | The workflow SHALL skip runs triggered by Dependabot. | Its runs get no Actions secrets |
| REQ-017 | The workflow SHALL NOT post anything when no open pull request matches the run's commit. | |

### 2.2 Owner-run bot actions
*As the organization owner, I want a bot to act on a repo under its own name, so its work is credited to it.*

| ID | Requirement | Notes |
|---|---|---|
| REQ-018 | A bot-actions run SHALL create the requested pull request, review, comment, reply or issue under the chosen bot's name. | |
| REQ-019 | A bot-actions run SHALL show, in its job summary, the URL of the pull request, review, comment, reply or issue it posted. | |
| REQ-020 | Text a bot posts through bot actions SHOULD be written in the voice of the *SpongeBob SquarePants* character the bot is based on, as its profile entry describes. | The organization owner's session writes it |

## 3. Non-functional requirements
Every subsection below is always present. One with nothing to require says "None." and why.

### 3.1 Security
| ID | Requirement | Notes |
|---|---|---|
| REQ-021 | The reports workflow SHALL NOT check out or run pull request code. | |
| REQ-022 | Text from a pull request, its CI run or bot-actions inputs SHALL reach shell steps only through environment variables or files, never through expression interpolation. | Script injection |
| REQ-023 | Posted text from the pull request or its CI run SHALL have mention, link, HTML, code-span and table characters removed, URLs made unclickable, and its length capped. | `://` becomes `: //`, so a hostile name can't post a working link |
| REQ-024 | Every bot token SHALL be limited to one repository and to the permissions its report or action needs. | The apps are installed on all repositories; each token is narrowed when it's minted |
| REQ-025 | The reports workflow's own `GITHUB_TOKEN` SHALL have read-only access to Actions, checks, contents and pull requests only. | Actions: the run's jobs; pull requests: the changed files; checks: CodeQL's check run; contents: the dependency diff |
| REQ-026 | The workflows SHALL NOT run AI or use any AI credential. | |
| REQ-027 | Third-party actions SHALL be pinned to a full commit SHA. | The organization's SHA-pinning policy enforces it too |
| REQ-028 | A bot-actions run SHALL fail before minting any token unless both its actor and its triggering actor are the organization owner. | Applies to owner-run bot actions; automatic reports never run them |
| REQ-029 | A bot-actions run SHALL fail before minting any token if the target repo name is malformed, or if the inputs its action needs are missing or not numeric where a number is required. | |
| REQ-030 | Bot-actions reviews SHALL always use the COMMENT event. | No approvals or change requests |
| REQ-031 | Workflows SHALL reference secrets by fixed names, never by computed names. | A computed name passes every secret to the runner |

### 3.2 Privacy
None. Reports restate public CI data and file names; nothing is stored or sent elsewhere.

### 3.3 Logging
None. Steps log only which reports they posted, and GitHub masks secrets in logs.

### 3.4 Reliability
| ID | Requirement | Notes |
|---|---|---|
| REQ-032 | A failed report SHALL NOT change the result of the repository's `ci` run. | Reports run as a separate workflow |

### 3.5 Performance
| ID | Requirement | Notes |
|---|---|---|
| REQ-033 | A report run SHALL time out after 15 minutes. | Up to 10 of them waiting for CodeQL |

### 3.6 Compatibility
| ID | Requirement | Notes |
|---|---|---|
| REQ-034 | The shared reports workflow SHALL keep its path, `.github/workflows/bot-reports-shared.yml`, stable. | Callers reference it at `@main` |

### 3.7 Operations
| ID | Requirement | Notes |
|---|---|---|
| REQ-035 | A repository SHALL be able to turn reports on by adding one caller file, with no other setup. | Org secrets reach all repos |
