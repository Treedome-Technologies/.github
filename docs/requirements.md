# Requirements

Keywords: **SHALL** (mandatory), **SHALL NOT** (prohibited), **SHOULD** / **SHOULD NOT** (recommended / discouraged), and **MAY** (optional), as in RFC 2119 and RFC 8174. They're normative only in uppercase; text without one is context, not a requirement.

Each row holds one requirement with one keyword, so it can be tested on its own. IDs run in reading order. Until the first release, renumber them to keep that order and update every citation; from the first release on they're permanent: never reuse or renumber them, and mark a dropped requirement "Removed" instead of deleting its row.

## 1. Scope
- **Purpose:** organization-level files and bot workflows for Treedome Technologies: the "Meet the team" profile, the owner-run bot actions, and a shared workflow that posts the bots' scripted reports on pull requests.
- **Users:** visitors to the organization page; contributors whose pull requests get reports; the organization owner, who runs the bot actions and maintains everything here.
- **Out of scope:** running AI. Bot actions post text the owner's own session wrote; nothing here runs AI.

## 2. Functional requirements

### 2.1 Bot reports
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
| REQ-008 | SquidBot's, K.R.A.B.S.'s and Sheldon's reports SHOULD each end with a line in that bot's voice, picked by the run ID from a fixed list for the report's outcome. | Fixed text only, nothing from the pull request |
| REQ-009 | SpongeBot SHALL post a welcome checklist when the pull request's author is a first-time contributor. | |
| REQ-010 | SpongeBot SHALL NOT post a welcome for any other author. | |
| REQ-011 | Each bot SHALL keep one report comment per pull request and update it on later runs instead of adding another. | |
| REQ-012 | The workflow SHALL report only on runs that finished with success, failure or a timeout. | Cancelled and waiting runs have no results |
| REQ-013 | The workflow SHALL skip runs triggered by Dependabot. | Its runs get no Actions secrets |
| REQ-014 | The workflow SHALL NOT post anything when no open pull request matches the run's commit. | |

### 2.2 Bot actions
*As the organization owner, I want a bot to act on a repo under its own name, so its work is credited to it.*

| ID | Requirement | Notes |
|---|---|---|
| REQ-015 | A bot-actions run SHALL create the requested pull request, review, comment, reply or issue under the chosen bot's name. | |
| REQ-016 | A bot-actions run SHALL show, in its job summary, the URL of the pull request, review, comment, reply or issue it posted. | |

## 3. Non-functional requirements
Every subsection below is always present. One with nothing to require says "None." and why.

### 3.1 Security
| ID | Requirement | Notes |
|---|---|---|
| REQ-017 | The workflow SHALL NOT check out or run pull request code. | |
| REQ-018 | Text from the pull request or its CI run SHALL reach shell steps only through environment variables or files, never through expression interpolation. | Script injection |
| REQ-019 | Posted text from the pull request or its CI run SHALL have mention, link, HTML, code-span and table characters removed, URLs broken, and length capped. | |
| REQ-020 | Each bot token SHALL be limited to the one repository and to pull request write and contents read permissions. | |
| REQ-021 | The workflow's own `GITHUB_TOKEN` SHALL have read-only access to Actions, checks, contents and pull requests only. | Checks and contents feed Sheldon's report |
| REQ-022 | The workflow SHALL NOT run AI or use any AI credential. | |
| REQ-023 | Third-party actions SHALL be pinned to a full commit SHA. | |
| REQ-024 | A bot-actions run SHALL fail before minting any token unless both its actor and its triggering actor are the organization owner. | |
| REQ-025 | A bot-actions run SHALL fail before minting any token if the target repo name is malformed, or if the inputs its action needs are missing or not numeric where a number is required. | |
| REQ-026 | A bot-actions token SHALL be limited to the target repository and to the permissions its action needs. | |
| REQ-027 | Bot-actions reviews SHALL always use the COMMENT event. | No approvals or change requests |
| REQ-028 | Bot-actions inputs SHALL reach shell steps only through environment variables, never through expression interpolation. | Script injection |
| REQ-029 | Workflows SHALL reference secrets by fixed names, never by computed names. | A computed name passes every secret to the runner |

### 3.2 Privacy
None. Reports restate public CI data and file names; nothing is stored or sent elsewhere.

### 3.3 Logging
None. Steps log only which reports they posted, and GitHub masks secrets in logs.

### 3.4 Reliability
| ID | Requirement | Notes |
|---|---|---|
| REQ-030 | A failed report SHALL NOT change the result of the repository's `ci` run. | Reports run as a separate workflow |

### 3.5 Performance
| ID | Requirement | Notes |
|---|---|---|
| REQ-031 | A report run SHALL time out after 15 minutes. | Up to 10 of them waiting for CodeQL |

### 3.6 Compatibility
| ID | Requirement | Notes |
|---|---|---|
| REQ-032 | Removed. | Replaced by REQ-033: callers follow `main` instead of releases |
| REQ-033 | The shared reports workflow SHALL keep its file name, job names and the secret and variable names it reads stable. | Callers use `@main`. The prefixes were shortened once, before the first release (2026-12-10) |

### 3.7 Operations
| ID | Requirement | Notes |
|---|---|---|
| REQ-034 | A repository SHALL be able to turn reports on by adding one caller file, with no other setup. | Org secrets reach all repos |
