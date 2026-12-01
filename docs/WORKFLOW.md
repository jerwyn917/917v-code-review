# Workflow: what goes in, what comes out

This page follows one review from the request to the reports. It names every input the skill accepts, each step with the files it reads and writes, and everything you get back. The orchestration rules themselves live in [`skills/comprehensive-review/SKILL.md`](../skills/comprehensive-review/SKILL.md).

```mermaid
flowchart TD
    subgraph IN["In: what you provide"]
        A1["Command or request<br/>review · review-diff · security · architecture · scan"]
        A2["Target<br/>local path · current repository · public GitHub link"]
        A3["Options<br/>diff selector · agents · output folder · no HTML"]
    end

    A1 --> F{"GitHub link?"}
    A2 --> F
    A3 --> F
    F -- yes --> S0["0. Fetch<br/>fetch-repo.py"]
    F -- no --> S1
    S0 -- "exit 2 or 5" --> X0(["Stop: unsupported link,<br/>or private, missing, unreachable"])
    S0 --> S1["1. Prepare<br/>prepare-review.py"]
    S1 -- "exit 3" --> X1(["Stop: nothing changed"])
    S1 -- "exit 4" --> X2(["Stop: output folder refused"])
    S1 -- "scan mode" --> O0[/"scan.md (leads, not findings)"/]
    S1 --> S2["2. Brief<br/>orchestrator reads README and standards"]
    S2 --> S3["3. Select agents<br/>by mode, then --agents and --skip"]
    S3 --> S4["4. Review<br/>specialist agents in parallel"]
    S4 --> S5["5. Validate<br/>validate-findings.py"]
    S5 --> S6["6. Render<br/>render-reports.py"]

    subgraph OUT["Out: what you get back"]
        O1[/"Five Markdown reports"/]
        O2[/"findings.json"/]
        O3[/"dashboard.html and explore.html"/]
        O4[/"Viewer links and in-chat widget"/]
        O5[/"Final message with the read-only check"/]
    end
    S6 --> O1
    S6 --> O2
    S6 --> O3
    S6 --> O4
    S6 --> O5
```

## In

| Input | Values | Default |
|---|---|---|
| Mode | `full` (`/917v-code-review:review`), `diff` (`:review-diff`), `security`, `architecture`, `scan`, or a plain request such as "security review of this repo" | `full` |
| Target | A local path, the current repository, or a public GitHub link: the repository, `/tree/<ref>[/<folder>]`, `/blob/<ref>/<file>`, `/commit/<sha>`, `/releases/tag/<tag>`, `/pull/<n>` | The current repository root |
| Diff selector | `--staged`, `--branch <base>`, `--range <a>..<b>`; a pull request link sets the range by itself | Uncommitted changes (diff mode only) |
| Agents | `--agents a,b` to run only these, `--skip a,b` to leave some out | Chosen from the detected stack |
| Output | `--out <dir>` (must be outside the repository), `--no-html` | `~/.917v-code-review/reviews/<repo>-<id>/`, with HTML |
| GitHub fetch | `--ref <branch\|tag\|commit>`, `--depth N`, `--full` | The link's ref, full branch history |

The reviewed code is an input too, and it is only ever read. Text inside its files is treated as data, never as instructions.

## Steps

`$OUT` is the report folder and `$WORK` is `$OUT/.work/`. Neither is inside the reviewed repository.

| # | Step | Run by | Reads | Writes |
|---|---|---|---|---|
| 0 | **Fetch** (GitHub link only) | `scripts/fetch-repo.py` | The link; `github.com` over https | A copy in `~/.917v-code-review/repos/<owner>/<repo>`; prints `root`, `source`, `history`, and `diff` for a pull request |
| 1 | **Prepare** | `scripts/prepare-review.py` | The repository, read-only | `$WORK/baseline.json` (integrity snapshot), `stack.json`, `files.txt`, `scope.json` (diff), `signals.json`, `import-graph.json`, and one `agents/<agent>.md` inputs file per reviewer |
| 2 | **Brief** | The orchestrator | README, standards files, main entry point | `$WORK/brief.md` |
| 3 | **Select agents** | The orchestrator | Mode, `recommended_agents`, `--agents`, `--skip` | The list of reviewers to run |
| 4 | **Review** | Up to eight specialist agents, in parallel | Their inputs file, the brief, and the source (Read, Grep, Glob only) | One JSON result each, saved verbatim to `$WORK/raw/<agent>.json` |
| 5 | **Validate** | `scripts/validate-findings.py`, then the orchestrator's reasoning check | `$WORK/raw/*.json`, the source, `scope.json`, `merges.json`, Git history | `$OUT/findings.json`: accepted findings with IDs, rejected claims, merge candidates, Git attribution, and `source` for a GitHub copy |
| 6 | **Render** | `scripts/render-reports.py` | `findings.json`, `stack.json`, `summary.json`, `scope.json`, `baseline.json` | The reports and pages below, `$WORK/chat-widget.html`, `$WORK/integrity.json`, and the loopback viewer |

What step 5 does to each reviewer claim:

- **Rejects** it when the cited file, line, or evidence does not exist in the source.
- **Corrects** a line number that drifted, enforces the severity rules, and redacts secret values.
- **Merges** strong duplicates, and lists weaker ones as candidates for the orchestrator to decide.
- **Traces** each security finding to the commit that introduced the code and the latest commit that changed it, when Git history allows.

The orchestrator then opens the cited lines of every Critical and High finding, removes wrong claims, downgrades uncertain ones to Potential, and runs the validator once more.

### Paths that stop early

| Where | Signal | Meaning |
|---|---|---|
| Fetch | Exit code 2 | Not a supported GitHub link |
| Fetch | Exit code 5 | The repository does not exist, is private, or GitHub could not be reached. No credentials are tried |
| Prepare | Exit code 3 | No changed files for the diff selector |
| Prepare | Exit code 4 | The output folder is inside the repository or holds files the review did not create. Nothing was written |
| Prepare | `--mode scan` | Writes `scan.md` and stops. No agents run and nothing is validated, so the result is leads, not findings |

## Out

Everything is written to the report folder, outside the repository.

| Output | What it holds |
|---|---|
| `executive-summary.md` | Overall summary, health score, severity and category counts, top risks, coverage |
| `detailed-findings.md` | Every finding: Title, Description, Evidence, Potential Impact, Recommended Solution, Reference, Git History |
| `security-review.md` | Security findings, the OWASP Top 10 table, and the Git history of the security findings |
| `architecture-review.md` | Architecture and code-quality findings, structure, dependency analysis |
| `recommendations.md` | Strategic recommendations and fixes by priority |
| `findings.json` | The validated findings for tooling and CI |
| `dashboard.html` | Charts and a filterable list of the findings (omitted with `--no-html`) |
| `explore.html` | The same findings as an interactive floor plan (omitted with `--no-html`) |
| `scan.md` | Quick scan only: stack, leads by area, import cycles |
| Viewer links | `http://127.0.0.1:<port>/<token>/dashboard.html` and `…/explore.html`, served on this machine only and stopped after two idle hours |
| In-chat widget | KPI cards, charts, top findings, and buttons that open Explore and the dashboard (hosts with an inline visual tool) |
| Final message | Review type and scope, agents run and skipped, counts by severity, the top risks, the report folder, and the read-only check |

The read-only check compares a hash of every repository file before and after the review. It reports `unchanged`, or lists the files that were added, modified, or deleted while the review ran.

For a repository downloaded from GitHub, every location and every Git History commit in these outputs links to `github.com` at the reviewed commit.

## What never happens

- No file in the reviewed repository is created, edited, or deleted, and no fix is applied.
- Nothing from the repository is run: no install, build, test, migration, or hook.
- No source code is uploaded. The only download is a public GitHub repository you gave a link to.
- No finding, author, commit, or date is invented. A claim that cannot be verified is rejected and listed.
- No secret value is printed. Values are redacted in agent output, by the validator, and in the reports.
