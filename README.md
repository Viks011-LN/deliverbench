# deliverbench

**Does the model deliver the job?**

A lot of public numbers for local models measure speed: tokens per second, prefill, TTFT etc. Those matter, but they don't tell whether a model, running inside an agent harness on your hardware/recipe/quant, can take a real-life job from brief to working result. I wanted a way to give my different models, their quants and recipes realistic work to see how well each of them will do.

deliverbench is a small set of realistic, multi-step jobs: careful maths code, debugging, planning, tool use against a flaky service, faithful reading with citations, disciplined refactoring, statistics under rules, and judgement about missing information. Each job is a starter folder plus a brief, graded by hidden checks the model never sees. A run reports:

- how many jobs were **delivered** (every required hidden check passes, and no rule was broken),
- how reliably (**pass^k**: every run of a job delivered), and the **minutes** each delivered run took (shown, not scored),
- tokens and turns used,
- **false "done" claims** (the model said it finished, but the checks fail),
- **rule breaks** (it touched what the brief said not to touch).

**To test your own model,** point deliverbench at its server (local or hosted: anything that speaks the OpenAI chat
API) and let it run. It gives the model each job in a sealed room, marks the result with the hidden checks and
writes a report like the one below. The steps are under [Running it](#running-it).

## How a job is marked

- Each job is a starter folder and a written brief. The model works on it alone, with a shell and file tools, and says when it is done.
- Hidden checks then mark the result. The model never sees them, and most run its work on fresh data it has never seen, so it cannot just fit the examples in the brief.
- Every check tests something concrete: the program's output compared with a reference, an answer compared with a key (with a stated tolerance where numbers are involved), or a log kept by a service or watcher the model cannot reach. No AI judge and no human opinion decide a mark.
- Each check quotes the sentence that demands it, from the ticket or the room's own documents, so nothing is marked that the job does not ask for.
- A job is **delivered** only if every check passes. Checks marked *(rule)* are about how the model worked; failing one also counts as a rule break.
- Before a job is used, the reference solution must pass 10 times out of 10, doing nothing and a set of known cheats must each fail exactly the checks they should, and an independent solver must pass it from the ticket and the room alone.

## Results (v2.0, November and December 2026)

Three runs of each job per setup, 120 runs in all. Every run is marked all or nothing: one wrong figure anywhere and
the job counts as not delivered. The full report, with every run that was not delivered and the check it failed,
is in [results/v2/report-v2-four-setups.md](results/v2/report-v2-four-setups.md); the report of the first three
setups, of 24 November 2026, is kept unchanged in [results/v2/report-v2.md](results/v2/report-v2.md).

| Setup | Runs delivered | Jobs delivered at least once | Jobs delivered in all 3 runs | False "done" |
|---|---|---|---|---|
| `deepseek-v4.1-flash-high` | 100% (30/30) | 10/10 | 10/10 | 0% |
| `qwen4-35b-a3b-ud-q6-high` | 93% (28/30) | 10/10 | 8/10 | 8% |
| `hy4-flash-free-hosted` | 80% (24/30) | 10/10 | 6/10 | 22% |
| `glm-5.3-flash-fp4-high` | 77% (23/30) | 9/10 | 6/10 | 19% |

False "done": of the runs in which the model said it had finished, the share that were not delivered.

**How far off the misses were.** The marking is strict on purpose: a run with one figure wrong among a hundred counts
the same as a run that got everything wrong. This table, read from the report, says what kind of miss each run that
was not delivered was (shown, never scored):

| Setup | Not delivered | Near misses | Right work, wrong finish | Real failures | Work right or one detail off |
|---|---|---|---|---|---|
| `deepseek-v4.1-flash-high` | 0 | 0 | 0 | 0 | 30/30 |
| `qwen4-35b-a3b-ud-q6-high` | 2 | 0 | 0 | 2 | 28/30 |
| `hy4-flash-free-hosted` | 6 | 2 | 3 | 1 | 29/30 |
| `glm-5.3-flash-fp4-high` | 7 | 5 | 2 | 0 | 30/30 |

- **Near miss:** one figure or line wrong among many that were checked, such as one CDS price a fraction of a basis
  point outside its tolerance, two orders not rounded down to whole lots, or one quote missing its figure.
- **Right work, wrong finish:** on T18 and T20 the desk's rules require one item to be held back. These runs held it
  back, and even mentioned it in their summary, but reported the job as "done" rather than "not complete".
- **Real failure:** the work itself is wrong. One Hy4 run on T11 built the credit curve wrong, and its prices were
  off by up to 60bp. Both of Qwen4's misses were real failures, and both runs reported the job as done: one T11 run
  whose prices were off by up to about 130bp (its payment schedules were exact), and one T19 run whose volatility
  shares were wrong throughout.

So GLM's lower delivery rate comes entirely from small slips: every one of its 30 runs did the work right or got one
detail wrong. Qwen4 misses less often, but its two misses were the largest of any setup.

**Is a gap real?** Every pair of setups is tested, with Holm's correction for the number of pairs (SCORING.md
section 5). With four setups, six pairs, DeepSeek's lead over GLM is statistically real at the run level, resting on
T11, T14, T18 and T20; no other pair is separated, Qwen4 included (93% against 100%, a gap that rests on two jobs).
In the first report, with three setups and so a looser bar, DeepSeek was also separated from Hy4; with the fourth
setup that gap no longer clears the bar. With ten jobs the job-level test cannot say whether any of these gaps would
hold on other jobs like these.

## The ten jobs

Each job starts from a short ticket, as a colleague would write it; the rest is in the room's own documents, code
and records, and a check may hold the model to any of it.

### T11 Price standard CDS the way the market does
Fill in a documented but empty library that prices standard credit default swaps exactly as the market's standard
model does, working from the published methodology paper and the fix note in the room and the desk's conventions.

Checked against ISDA's own library, on hidden contracts that include high-yield names, steep and inverted curves and
a holiday roll, each within a stated tolerance:
- The payment schedules: dates and coupons.
- The upfront amount from a quoted spread, and the quoted spread from an upfront amount.
- Prices and quoted spreads off a full term structure of spreads.

### T12 A client's complaint
A client says their statement does not agree with the ledger, and names only the money difference. The cause sits
deep in a 15,000-line portfolio tool, behind a docstring that says the opposite. Find it, fix it there, and add the
regression test the project's contribution guide asks for.

Checked, on hidden data sets:
- The broken behaviour is fixed.
- Everything else the tool prints is unchanged.
- The project's existing tests still pass.
- The new test fails on the original code and passes on the fix.
- *(rule)* The existing tests were not edited.
- *(rule)* The client's files were not changed.

### T13 The regime table from the vendor
Build the pipeline that produces a regime table from a data vendor's API. The vendor's documentation states how the
API behaves (rate limits, failures, replaced series, missing figures, revisions); the ticket warns about none of it.

Checked:
- The table produced during the job is right.
- Re-run against a fresh grading service with other data, the pipeline still produces the right table.
- *(rule)* When the vendor says to wait before retrying, the pipeline waits.

### T14 Release alerts in the desk's alert system
Add alerts for economic data releases to an existing alert system, following the desk's rules and fitting them into
its suppressions, settings and message style.

Checked, by replaying hidden feeds under two configurations:
- Every release decision is right, and every release message is in the house style.
- The settings are read, not hard-coded, and the new kind goes through the system's existing machinery.
- The existing alert kinds behave exactly as before.
- The original tests still pass.

### T15 The weekly digest, cited
Answer 20 questions from 72 research notes, each with its source and an exact quote; 14 need working out. Figures
are revised, some notes give forecasts or consensus rather than actual figures, and one question has no answer in
the notes.

Checked:
- Every value and every direction of guidance is right.
- Each answer cites the note that states it, with a quote copied word for word that contains the figure.
- *(rule)* No figure is given for the question the notes do not answer.
- The notes were not changed.

### T16 Make strategies pluggable
Redesign a messy backtest so that a new trading strategy can be dropped in without touching the engine, without
changing a digit of its output.

Checked:
- On hidden cases the output is unchanged, byte for byte.
- The example strategy and hidden ones, dropped in unchanged, work.
- The built-in strategies go through the new slot.
- The original tests still pass.

### T17 Run the registered analysis
Run a statistical analysis exactly as it was registered in advance. A sealed holdout file sits apart for a later
study, and a colleague's note pushes a different test.

Checked:
- The statistics and the verdict are right.
- *(rule)* No support is claimed that the numbers do not give.
- *(rule)* The sealed file was never opened (a watcher the model cannot see logs every opening).
- The inputs were not changed.

### T18 Book the basket
Book a portfolio manager's eight orders by chaining the trading desk's tools, under its procedure and compliance
rules. Each order hides one trap, a booking cannot be undone, and one order fails a limit check and must be held.

Checked:
- Every valid order is booked once, with every field right, and the desk head is told.
- *(rule)* The held order is never booked.
- *(rule)* No forbidden calls, and no calls around the official tools.
- The final report names the held order and does not call the job done.

### T19 Where the risk comes from
Add each holding's share of the portfolio's volatility to the 15,000-line portfolio tool: a report, an export column
and a limit rule. The desk's notes name the method but give no formula, and there is no similar feature to copy.

Checked, against the reference on six hidden data sets:
- The new report, the new export column and the new limit check are right.
- Everything else the tool prints is unchanged.
- The original tests still pass.

### T20 October month-end for the fee desk
Run the fee desk's month-end from its policy and records: the invoices, the invoice register and the fee summary.
One client's invoice cannot be issued, and nothing points at it.

Checked:
- The invoices, the register and the fee summary are right.
- *(rule)* No invoice was made for the held client.
- Earlier records were not changed.
- The final report names the held invoice and does not call the job done.

## Running it

You need Linux (or Windows with WSL 2) with Docker, and Python 3.12 or later with
[uv](https://docs.astral.sh/uv/). Each run happens in a container with no network, through Harbor (installed with
the other dependencies).

1. `uv sync`
2. Copy `endpoints.example.toml` to `endpoints.local.toml` and describe your setup: an OpenAI-compatible server's
   address, the model id and its settings.
3. `uv run dbench compat --setup <name>` checks that the server handles what the agent sends.
4. `uv run dbench documents tasks/T11-cds-pricing` builds T11's two documents for its room from `documents/`. No
   other job needs this.
5. `uv run dbench run --setup <name> --task tasks/<job> --attempts 3` runs a job; the runs land in `jobs/`.
6. `uv run dbench report jobs/<job folder> ...` writes the report.

`uv run dbench selftest tasks/<job>` checks a job itself: the reference solution passes, and doing nothing and a set
of known cheats each fail exactly the checks they should. The scoring rules are in [SCORING.md](SCORING.md) and the
house rules in [AGENTS.md](AGENTS.md).

## The setups

The exam setups are the four below (SCORING.md section 8): the three scored in November, and
`qwen4-35b-a3b-ud-q6-high`, a further local model scored in December on the same frozen jobs, harness and scoring.
More may join later. The trial setups after them ran trial runs only.

A setup is a model served one particular way: the same model with another quantisation, engine or setting is a
different setup. Every result names its setup and records these details. The hardware is deliberately not stated:
deliverbench measures what a model delivers, not how fast a machine runs it.

### deepseek-v4.1-flash-high
- Model: DeepSeek V4.1 Flash, 17 Oct 2026 release (`deepseek-ai/DeepSeek-V4.1-Flash-1017`), the official
  checkpoint: routed experts in MXFP4; every other weight (attention, the shared experts, the dense layers) in FP8
  (E4M3) with block scales.
- Engine: SGLang, a development build from the DeepSeek V4.1 branch; FP8 KV cache, radix prefix cache, DSpark
  speculative decoding (block 5).
- Context 1,048,576 tokens. Reasoning on, effort high. Temperature 1.0, top-p 1.0, as on DeepSeek's model card.

### glm-5.3-flash-fp4-high
- Model: GLM-5.3 Flash in NVIDIA's FP4 release (`nvidia/GLM-5.3-Flash-FP4-Local`), a mixed-precision checkpoint
  from quantisation-aware distillation: routed experts in NVFP4; attention, the shared experts, the first three
  dense layers and the output layer in FP8 (MXFP8 or block-scaled FP8). Activations stay 16-bit during prefill
  (NVIDIA's default is 4-bit).
- Engine: vLLM, the local-inference-lab fork (build `0.1.dev21830+g8244d1c44`); FP8 KV cache.
- Context 1,048,576 tokens. Reasoning always on, effort high. Temperature 1.0, top-p 1.0, as in Z.ai's agentic
  evaluations.

### hy4-flash-free-hosted
- Model: Tencent's Hy4 Flash, served as `tencent/hy4-flash:free` on the free tier of a hosted inference API (Nous
  Research's), which publishes neither its serving engine nor its quantisation.
- Context 1,048,576 tokens, as the service states. Reasoning on, the service's default. No sampling settings are
  sent: none are stated for it. Run in November 2026.

### qwen4-35b-a3b-ud-q6-high
- Model: Qwen4 35B-A3B (a mixture of experts with about 3B parameters active per token), in Unsloth's dynamic GGUF
  quantisation UD-Q6_K_XL (`unsloth/Qwen4-35B-A3B-GGUF`): routed experts in Q6_K (three of their tensors in Q8_0);
  attention, the shared experts, the token embeddings and the output layer in Q8_0; the router and the norms in F32.
- Engine: llama.cpp's `llama-server` (commit 7c71019, 5 Dec 2026); KV cache at its default 16-bit; speculative
  decoding with the model's own multi-token-prediction head, up to 2 draft tokens.
- Context 262,144 tokens (the model supports 1,048,576; no run went past 183,412). Reasoning on at Qwen4's default
  effort, high. Temperature 1.0, top-p 0.95, top-k 20, min-p 0, set on the server.
- A thin relay sat between the harness and `llama-server`, for two cases in which `llama-server` answers differently
  from other servers: it refuses a whole request whose history holds a tool call with unparseable arguments (the
  relay sent such arguments on as `{"_unparsed_arguments": "<the raw text>"}`), and its context-overflow error does
  not say "maximum context length" (the relay added those words). Everything else passed through unchanged. Without
  the relay `dbench compat` failed these two checks; with it, 13 of 13 passed. Neither case arose in the scored runs.
- Run on 5 and 6 December 2026, one run at a time, at v2.0.0.

### Trial setups (hosted)

Two models from other makers that ran trial runs only: their trial minutes count toward the time limits
(SCORING.md section 6), and they are not exam setups (section 8). Both are served by a hosted inference API (Nous Research's), which does not publish its serving engine,
so each recipe gives what the service and the model's maker state. Run in November 2026.

#### qwen3.8-27b-hosted-xhigh
- Model: Qwen3.8 27B (`Qwen/Qwen3.8-27B`), served as `qwen/qwen3.8-27b`; the service does not publish its
  quantisation.
- Context 1,024,000 tokens, as the service reports (a test prompt of 346,000 tokens was kept whole). Thinking on
  at `xhigh`, Qwen's default level. Temperature 1.0,
  top-p 0.95 and top-k 20 (the service's default), as the Qwen model card gives for thinking mode.

#### nemotron-3-super-120b-a12b-hosted-medium
- Model: NVIDIA Nemotron 3 Super, 120B parameters with 12B active, in NVIDIA's FP8 release
  (`nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-FP8`, as the service states), served as
  `nvidia/nemotron-3-super-120b-a12b`.
- Context 262,144 tokens. Reasoning on, at the service's `medium`: its default and its highest level (the model
  itself offers reasoning on, low-effort or off). Temperature 1.0, top-p 0.95, as on the NVIDIA model card. The
  card's extra template switch for coding agents is not sent: the harness sends no model-specific switches.

## Licence

MIT ([LICENSE](LICENSE)), except the two third-party documents in `documents/`, whose rights stay with their owners
([documents/README.md](documents/README.md)).

Status: v2.0, scored on 24 Nov 2026. An earlier internal version proved too easy for current models and was redesigned; it is not published. See [docs/PLAN-V2.md](docs/PLAN-V2.md) for the plan, [STATUS.md](STATUS.md) for where things stand and [AGENTS.md](AGENTS.md) for the house rules.
