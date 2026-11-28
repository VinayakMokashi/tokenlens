# tokenlens

Understand what your Claude Code sessions cost, and why.

tokenlens reads the JSONL transcripts Claude Code writes under
`~/.claude/projects`, prices every API call at the model that actually ran
it, and explains where the money went: how the context window grew, which
tool results were expensive to carry, what compaction saved, and what the
same work would have cost on another model. It ships a dependency-free CLI
and an optional local web dashboard.

```text
$ tokenlens analyze tests/fixtures/sample-session.jsonl

Session: Fix failing test in app.py
===================================
Project:   C:/Users/Someone/Projects/demo-app
Session:   sample-session
When:      2026-09-01 10:00 -> 2026-09-01 10:03   (active 2m 55s, wall 2m 55s)
Claude:    2.1.263   models: claude-opus-5, claude-sonnet-5   branch: main
Turns:     6 API calls for 1 prompts   subagents: 0   compactions: 1   API errors: 1

Cost
----
Total (this conversation):  $0.209

Category                       Tokens     Cost  Share
-----------------------------  ------  -------  -----
Cache read (carrying context)     64K   $0.031    15%
Cache write (1h, 2x input)        17K   $0.167
Cache write (5m, 1.25x input)       0    $0.00
Cache write (all)                 17K   $0.167    80%
Fresh input                        50  $0.0002     0%
Output (incl. thinking)           580   $0.012     5%

Carrying existing context:  $0.031 (15%)    New work:  $0.179
Cache hit rate:             79.4% of prompt tokens served from cache; cache saved $0.277 vs. uncached input
Unit cost:                  $0.209 per prompt, $0.035 per API call

By model (including subagents)
------------------------------
Model            Turns  Context tokens  Output tokens     Cost  Share
---------------  -----  --------------  -------------  -------  -----
claude-opus-5        5             76K            380   $0.206    99%
claude-sonnet-5      1            5.0K            200  $0.0030     1%

Context window
--------------
Peak 17K tokens, mean 14K per call.

Phase  Turns  Start ctx  Peak ctx  End ctx     Cost
-----  -----  ---------  --------  -------  -------
    1    1-5        12K       17K      17K   $0.206
    2    6-6       5.0K      5.0K     5.0K  $0.0030
  compaction after turn 5 (auto): 40K -> 5.0K at 2026-09-01 10:02

Tool calls (this conversation)
------------------------------
Tool  Calls  Errors  Result chars  ~Tokens  Largest result
----  -----  ------  ------------  -------  ---------------------
Read      3                90,000      22K  30,000 C:/proj/app.py
Edit      1                    26        6  26 C:/proj/app.py
Bash      1       1            18        4  18 pytest -q

Same conversation on another model (first-order estimate)
---------------------------------------------------------
Model               Cost  vs. actual
----------------  ------  --------------
Claude Fable 5.1  $0.380  +$0.170 (+81%)
Claude Opus 5     $0.214  +$0.0046 (+2%)
Claude Sonnet 5   $0.086  -$0.124 (-59%)
Claude Haiku 4.5  $0.043  -$0.167 (-80%)

Findings
--------
Estimated avoidable spend: ~$0.040 of $0.209 (19%)

 1. [WARN] Re-read an unchanged file (7.5K tokens)  (~$0.0053 avoidable)
      Turn 3 read C:/proj/app.py again although it was read in turn 1 and not
      modified since. The earlier copy was still in context, so this added
      30,000 duplicate characters worth about $0.0053 over the rest of the
      phase. The estimate counts 500 tokens, not ~7.5K: the next call, which
      carries all of this turn's results, wrote only 500 tokens to cache.
      Reference the earlier read or ask for a specific line range.

 2. [info] Read pulled ~7.5K tokens into context  (~$0.035 avoidable)
      Turn 1: Read(C:/proj/app.py) returned 30,000 characters. Those tokens
      were written to cache by the next call and re-read on 3 more calls
      before the next compaction, for about $0.035 in total. The estimate
      counts 3.0K tokens, not ~7.5K: the next call, which carries all of this
      turn's results, wrote only 3.0K tokens to cache. Read a slice with
      offset/limit, or Grep for the lines you need.

 3. [info] Read pulled ~7.5K tokens into context  (~$0.0053 avoidable)
      Turn 3: Read(C:/proj/app.py) returned 30,000 characters. Those tokens
      were written to cache by the next call and re-read on 1 more call before
      the next compaction, for about $0.0053 in total. The estimate counts 500
      tokens, not ~7.5K: the next call, which carries all of this turn's
      results, wrote only 500 tokens to cache. Read a slice with offset/limit,
      or Grep for the lines you need.

 4. [info] Read pulled ~7.5K tokens into context
      Turn 5: Read(C:/proj/app.py) returned 30,000 characters. No later call
      in this phase carried that result (the context was compacted or the
      session ended first), so no saving is counted. Read a slice with
      offset/limit, or Grep for the lines you need.

 5. [info] 1 API error during the session
      Claude Code logged 1x 429 rate_limit. These are not billed, but rate-
      limit errors mean work stalled until the limit reset. If they cluster,
      spread heavy sessions out or reduce context size so each turn consumes
      less of the quota.

Costs are API-equivalent estimates from recorded token counts at public per-
token rates. Subscription (Pro/Max) users pay a flat fee; the figures show
what the same usage would cost on the API and how it compares across sessions.
```

That is the complete report for the synthetic transcript bundled with the
tests, so the same command in a clone reproduces it (times print in your
local time zone; this run used UTC).

## Why another token counter

Most analyzers total up tokens and multiply by a rate. That answers "how
much" but not "why", and in Claude Code the "why" is almost always the same
thing: **the whole conversation is re-sent on every API call.** A file you
read in turn 5 is written to cache on turn 6 and paid for again, as a cache
read, on turn 7, 8 and every turn after that until the context is
compacted. In long sessions this carry cost is over half the bill, and it
is invisible in a token total.

tokenlens is built around that observation:

- Every turn records the **context size** the model received (fresh input +
  cache read + cache write) so you can see the window grow and reset.
- Cost is split into **carrying existing context** vs. **new work**.
- Findings price a tool result by how many turns it was carried, not as if
  it were seen once.
- Compaction events split the session into **phases** with their own cost.

## Features

- **Accurate pricing.** Per-turn rates for the model that ran that turn,
  including the Claude 5 family (Fable 5.1, Fable 5, Opus 5, Sonnet 5), the
  4.x generation, and legacy 3.x models. Cache writes are priced by TTL
  tier (1.25x input for 5-minute, 2x for 1-hour, which is what Claude Code
  mostly uses). Opus 5 fast mode is recognised. Unknown model IDs fall back
  to their family and are flagged, never silently mispriced. Override any
  rate with a JSON file.
- **Subagents included.** Transcripts spawned by the Agent tool and by the
  Workflow tool (`subagents/workflows/wf_*/`) are attached to their parent
  session. On a machine that uses workflows they can be a third of total
  spend.
- **Dollar-quantified findings.** Context bloat, duplicate file reads (a
  re-read after an edit is not flagged), large tool results, cache misses
  and model switches, error streaks, heavy thinking, subagent share, and API
  errors, each with a plain-language explanation and a conservative
  saving estimate.
- **What-if pricing.** The same conversation re-priced on Fable 5.1, Opus 5,
  Sonnet 5, and Haiku 4.5.
- **Cross-session views.** Totals by project, model, and day; a ranked
  waste feed across every session; `--days N` windows.
- **Four output formats.** Human-readable text, versioned JSON, a Markdown
  write-up, and one CSV row per turn.
- **Web dashboard** (optional): context-growth charts with compaction
  markers, daily spend, findings, and a JSON API. Runs on localhost;
  nothing leaves your machine.
- **Robust on real data.** UTF-8 with replacement, malformed lines counted
  not fatal, Windows paths handled, project identity taken from the
  transcript's own `cwd` field instead of decoding directory names.
- **Zero dependencies** for the CLI. Python 3.9+.

## Install

```bash
pip install git+https://github.com/VinayakMokashi/tokenlens.git

# with the web dashboard
pip install "tokenlens[web] @ git+https://github.com/VinayakMokashi/tokenlens.git"
```

Or from a clone:

```bash
git clone https://github.com/VinayakMokashi/tokenlens.git
cd tokenlens
pip install -e ".[dev]"   # includes Flask and pytest
```

## Usage

```bash
tokenlens analyze latest                 # your most recent session
tokenlens analyze 2be1a3d1               # any session by ID prefix
tokenlens analyze path/to/session.jsonl  # any transcript file
tokenlens analyze latest --markdown      # shareable write-up
tokenlens analyze latest --json > s.json # everything, machine-readable
tokenlens analyze latest --csv turns.csv # one row per API call

tokenlens sessions                       # every local session, newest first
tokenlens sessions --project verifier    # filter by project path
tokenlens summary --days 30 --daily      # totals by project/model/day
tokenlens findings --min-dollars 1       # waste feed across sessions
tokenlens models                         # the pricing table in use
tokenlens web                            # dashboard at http://127.0.0.1:8765
```

Try it without your own data using the bundled synthetic transcript:

```bash
tokenlens analyze tests/fixtures/sample-session.jsonl
```

Transcripts are read from `~/.claude/projects` by default. Point elsewhere
with `--projects-dir DIR` or the `TOKENLENS_PROJECTS_DIR` environment
variable.

## How costs are computed

Anthropic bills four kinds of tokens on every call, and Claude Code records
all four in `message.usage`:

| Category | Rate (relative to input) | What it is in Claude Code |
|---|---|---|
| Fresh input | 1x | Almost nothing; the new user message |
| Cache write, 5-minute | 1.25x | Rare |
| Cache write, 1-hour | 2x | Everything new that enters context: tool results, your prompt, the model's own previous reply |
| Cache read | 0.1x (0.025x on Fable 5.1) | The entire conversation so far, re-sent every call |
| Output | 5x | The reply, including extended thinking |

Base rates per million tokens (Anthropic first-party API):

| Model | Input | Output |
|---|---:|---:|
| Claude Fable 5.1, Fable 5 | $10 | $50 |
| Claude Opus 5, 4.8, 4.7, 4.6, 4.5 | $5 | $25 |
| Claude Opus 4.1, 4 | $15 | $75 |
| Claude Sonnet 5 | $2 | $10 |
| Claude Sonnet 4.6, 4.5, 4, 3.7 | $3 | $15 |
| Claude Haiku 4.5 | $1 | $5 |

Run `tokenlens models` for the full table with cache and fast-mode rates.

**These are API-equivalent figures.** If you use Claude Code on a Pro or Max
subscription you pay a flat fee, not per token. The numbers still tell you
what the same usage would cost on the API, which sessions are expensive
relative to others, and how much of your plan's quota each habit consumes.

### Overriding rates

When a new model ships, or you are billed through a platform with different
prices, pass a JSON file:

```json
{
  "claude-opus-5": { "input": 5.0, "output": 25.0 },
  "claude-opus-6": {
    "input": 6.0, "output": 30.0,
    "pattern": "opus-6\\b", "display": "Claude Opus 6", "family": "opus",
    "cache_read_multiplier": 0.1, "cache_write_1h_multiplier": 2.0
  }
}
```

```bash
tokenlens --pricing rates.json analyze latest
```

Existing keys have their rates replaced; new keys are added ahead of the
family fallbacks.

## What the findings mean

| Rule | Severity | What it detects | Saving estimate |
|---|---|---|---|
| `context_bloat` | warning / critical | Runs of turns with context above 400K tokens | Cache reads above a 60K "healthy" context |
| `duplicate_read` | warning | A file read again with no Edit/Write to it in between | Write + carry cost of the duplicate |
| `large_tool_result` | info / warning | A single result over 16K characters | Write + carry cost until the next compaction |
| `cache_miss` | info | A call reads far less from cache than the previous call carried and re-writes the rest: a break longer than the cache lifetime, or a change to the prompt prefix | none (explained, not avoidable) |
| `model_switch` | info | Zero cache reads because the model changed; prompt caches are per model | none (explained) |
| `error_streak` | warning | Three or more consecutive failing tool calls | none (behavioural) |
| `thinking_share` | info | Extended thinking above 60% of output tokens, with effort levels used | none (points at the effort setting) |
| `subagent_share` | info | Subagents above 30% of session cost | none |
| `api_errors` | info | Rate limits and server errors (unbilled, but they stall work) | none |
| `estimated_pricing` | warning | A model ID not in the table; costs used family rates | none |

Thresholds live in `tokenlens.findings.Thresholds` and can be tuned when
calling the library directly. A tool result enters the context on the next
call, which writes it to cache, and is re-read on every call after that
until the next compaction. A result with no later call in its phase saves
nothing, and a turn's results are never counted as more tokens than the
next call wrote to cache. The headline "estimated avoidable" figure counts
each tool result once, even when it is both a duplicate read and a large
result. When a `context_bloat` finding exists, the per-result savings whose
carry window overlaps its turn range in the same session are not added to
the total, while findings from other sessions or other phases still count
in full.

## Web dashboard

```bash
pip install "tokenlens[web]"
tokenlens web
```

The dashboard shows spend over time, by project and by model; a ranked
findings feed; and for each session a chart of context size per API call
with compaction markers, cost per call, phases, tools, subagents, and every
turn. Charts follow a few fixed rules: one axis per chart, thin marks,
hairline grids, a colorblind-safe palette, dark mode, and a table beside
every chart.

Parsed sessions are cached in memory and re-read only when a transcript
changes. A JSON API (`/api/summary`, `/api/sessions`, `/api/session/<id>`,
`/api/findings`) exposes the same data. You can also upload a transcript
from another machine; it is parsed in memory and never written to disk.

## Using tokenlens as a library

```python
from tokenlens.parser import parse_session
from tokenlens.analysis import analyze_session
from tokenlens.findings import detect_findings

session = parse_session("~/.claude/projects/<project>/<session>.jsonl")
report = analyze_session(session)
print(report.cost.total, report.carry_share, report.peak_context)
for finding in detect_findings(session):
    print(finding.severity, finding.title, finding.est_dollars_saved)
```

Modules, in dependency order:

| Module | Role |
|---|---|
| `models` | Dataclasses: `TokenUsage`, `CostBreakdown`, `Turn`, `Session`, ... |
| `pricing` | Model-ID resolution and rate cards |
| `parser` | JSONL transcript to `Session` |
| `discovery` | Find transcripts on disk, attach subagents |
| `analysis` | Context series, phases, what-if, aggregation |
| `findings` | Waste-detection rules |
| `formatting`, `report`, `export` | Text, JSON, Markdown, CSV rendering |
| `cli` | Command-line entry point |
| `web` | Flask dashboard (optional) |

## About the transcript format

Claude Code's transcript format is undocumented. The parser's module
docstring records what tokenlens relies on: how multi-line assistant
messages share a `message.id`, where cache-tier splits live, how compaction
boundaries and API errors are marked, and where subagent transcripts are
stored. If a future Claude Code release changes the layout, that docstring
is the place to start.

## Development

```bash
pip install -e ".[dev]"
pytest
```

Tests build synthetic transcripts from helpers in `tests/conftest.py`; no
real session data is used or committed (`.gitignore` rejects `*.jsonl`
outside `tests/fixtures/`). CI runs the suite on Linux, macOS, and Windows
across Python 3.9, 3.12, and 3.13.

## Acknowledgements

tokenlens started as a rewrite of
[claude-token-analyzer](https://github.com/devraj-raghuvanshi/claude-token-analyzer)
by Devraj Raghuvanshi, whose root-cause approach to token waste inspired the
findings layer here.

## License

MIT. See [LICENSE](LICENSE).
