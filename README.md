# CodeGuard AI

**An Authorship-Evidence System for Detecting Copied, Outsourced and AI-Generated Code**

Final-year B.Tech major project · Department of Computer Science & Engineering  
Invertis University, Bareilly · AY 2026–27

Live: <https://codeguard-web-fa15.onrender.com> (free tier, sleeps when idle)

---

## The problem

Existing code-plagiarism tools (MOSS, JPlag) compare submissions against each
other. That catches one thing: two students who shared a file.

It misses the two forms of dishonesty that now matter more:

- **Outsourced code** — written by a paid third party. It matches nobody in the
  cohort, so a pairwise comparator sees nothing.
- **AI-generated code** — produced by an LLM. Every generation is textually
  distinct, so pairwise similarity is near zero by construction.

CodeGuard AI is built to address all three cases. How far it succeeds on each is
measured and reported below, including where it does not.

## What this is — and what it is not

This is an **evidence system**, not a verdict machine.

It produces a **Review Priority Score (RPS)** whose only job is to rank the
faculty review queue, alongside inspectable evidence for every score. A human
makes every decision. Nothing is automated beyond the ranking.

A false accusation costs a student a year; a missed case costs a mark. That
asymmetry decided the whole design.

## The three layers

| Layer | Signal | Method | In live scoring? |
|---|---|---|---|
| 1 · Structural | Copied code | Syntax trees + tree edit distance | **Yes** |
| 2 · Behavioural | Outsourced code | Per-student stylometric baseline | **Yes** |
| 3 · Authorship | LLM-generated code | n-gram classifier, logistic regression | **No — measured offline** |

```
RPS = (w1·structural + w2·behavioural + w3·authorship) / active weight
```

A transparent weighted sum with per-course, per-language weights set by faculty
and displayed in the evidence view. Deliberately not a learned model: there is
no labelled cheated/honest dataset to train one, and a black box is not
defensible in a disciplinary hearing.

A layer that cannot run has its weight removed from the sum and the rest
renormalised. **A missing signal is recorded as missing, never scored as zero.**
Without that renormalisation a verbatim copy from a student with no behavioural
baseline would cap at 0.4 and never reach the 0.5 review threshold.

`w3` is configured and recorded on every result, and nothing fills it, because
Layer 3 is not deployed. The reason is in the results below.

## Results

Measured, not projected. Every figure here is produced by a script in
`apps/detector/measurements/` that is committed and can be re-run.

**Layer 3, authorship** — logistic baseline on 351 items in 102 groups,
group-disjoint split, 118 held out:

| measure | result |
|---|---|
| ROC AUC overall | 0.9521 |
| human files correctly left alone | 93.2% (41/44) |
| grade 1 — raw AI code | 88.0% (22/25) |
| grade 2 — AI code, identifiers renamed and comments stripped | 80.0% (20/25) |
| **grade 3 — AI code mixed into a human file** | **37.5% (9/24)** |

The last row is the important one and the reason Layer 3 is not wired in. A
classifier strong on the easy case and weak on the realistic one would shift a
student's ranking on the strength of a signal that is weakest exactly where it
would be relied upon.

Two confounds were tested and rejected: the `if __name__ == "__main__"` idiom
reaches 0.7499 alone but removing it moves the model from 0.9521 to 0.9616, and
Python-era idiom shows no meaningful gap between the classes.

**Layer 2, behavioural** — on a 214-pair splice corpus, Layer 2 scored *lower*
on files with another author's code spliced in than on the clean originals, at
every fraction tested. The mechanism is diagnosed rather than guessed: the score
is a root-mean-square distance from the student's own mean, and a distance has
no direction. The donor sits above the student in 0.462 to 0.500 of pairs across
the four scored features, so the displacement a splice applies is a coin flip.
A whole-file magnitude cannot detect a partial, signed substitution.

**Layer 3 fails in the same place, by a different method on a different
corpus.** Two layers, one conclusion: this class of system catches wholesale
substitution and misses partial substitution. That agreement is the project's
real finding, because it is a finding about the problem rather than a score.

No ROC AUC is quoted for Layer 1, Layer 2 or the combined RPS. Figures once
cited for those traced to a script that is not in the repository and were
retracted. See `apps/detector/measurements/README.md`.

## Baseline integrity

Layer 2 compares a submission against the student's own history, which assumes
that history is authentic. If a student used AI from their very first
submission, the baseline is poisoned — and the failure inverts. The poisoned
baseline becomes "their style", so their first honest submission deviates
sharply and gets flagged. The dishonest work looks clean; the honest work gets
accused.

The mitigations actually implemented:

1. **Anchor samples** — a baseline is usable only if at least one anchor is
   invigilated. Every submission carries a `provenance` field.
2. **Trust-weighted baseline** — invigilated `1.0`, take-home `0.6`, unknown
   `0.4`. Baseline confidence is stored with every result and `w2` is
   attenuated when confidence falls below the configured minimum.
3. **Score but do not absorb** — an unverified submission is evaluated against
   the baseline but never added to it without faculty nomination, and
   nomination deliberately does not require Layer 2 to have passed. A layer
   cannot be part of its own precondition.
4. **Low-variance flag** — a student whose own work barely varies produces a
   large deviation for almost any change. Their intra-student variance is
   ranked against the cohort, with that student excluded from the population,
   and reported beside the score. It never changes the number.
5. **Cohort health flag** — when every denominator has fallen back to the
   variance floor, or most scored peers are already pinned at the maximum, the
   result says so in plain English rather than returning a confident-looking 1.0.

**Known limitation, stated openly:** with no invigilated anchors and a student
who has used AI consistently since their first submission, Layer 2 will not
catch them. On current evidence neither will Layer 3, which is why it is not
deployed.

## Architecture

```
            ┌──────────────┐   ┌──────────────┐
            │  React web   │   │   Android    │
            └──────┬───────┘   └──────┬───────┘
                   │                  │
                   └────────┬─────────┘
                            │ REST + JWT
                   ┌────────▼─────────┐
                   │   Node API       │
                   │  auth · storage  │
                   │  orchestration   │
                   └──┬────────┬──────┘
                      │        │
          ┌───────────┘        └─────────┬───────────────┐
          │                              │               │
    ┌─────▼─────┐                 ┌──────▼─────┐  ┌──────▼─────┐
    │  MongoDB  │                 │   Redis    │  │   Python   │
    │  data +   │                 │   queue    │  │  detector  │
    │   files   │                 │  (BullMQ)  │  │            │
    └───────────┘                 └────────────┘  └────────────┘
```

The Python detection service is a separate process because tree-sitter and
APTED exist only in Python, and because tree edit distance is CPU-bound work
that would block Node's event loop. Analysis is queued through Redis rather
than called synchronously, so an upload returns immediately and the status
moves as the worker progresses.

The detector is **stateless**. It never touches the database, which is what
lets its dependencies be pinned and an old score be reproduced: a grammar
change would parse the same source into a different tree and silently change a
result, so `DETECTOR_VERSION` is only a meaningful promise if the versions
beneath it cannot move.

Submitted files live in MongoDB. Object storage was removed in November:
submissions are capped at 256 KB and a MongoDB document holds 16 MB, so the
extra service was not justified.

## Tech stack

| Layer | Technology |
|---|---|
| Web frontend | React 19 · TypeScript · Vite · hand-written CSS |
| Mobile | Kotlin · Jetpack Compose · Material 3 · OkHttp · DataStore |
| API tier | Node.js 22 · Express 5 · TypeScript · Mongoose · Zod · JWT · bcrypt · Helmet · Pino · BullMQ |
| Detection | Python 3.11 · FastAPI · Pydantic · tree-sitter · APTED |
| Measurement | scikit-learn · NumPy |
| Data | MongoDB · Redis |
| DevOps | Docker · Docker Compose · GitHub Actions · Render |
| Testing | Vitest · Supertest · pytest · Ruff · ESLint |

Named in the synopsis and **not used**: Kubernetes, ClickHouse, Tailwind CSS,
IBM Project CodeNet. PyTorch and Hugging Face Transformers are imported by
`train_codebert.py` only, which has never been run.

## Repository layout

```
apps/
  web/            React dashboard (faculty + student)
  api/            Node + Express REST tier, and the background worker
  detector/       Python + FastAPI detection service
    app/            the service itself
    tests/          121 pytest tests
    measurements/   the evaluation scripts and their README
infra/            docker-compose.yml, .env.example
docs/             project notes, status, report sources, deployment guide
.github/          CI workflows
.githooks/        pre-push gate
```

The Android client is built and deployed but its source is **not yet in this
repository**.

## Getting started

**Prerequisites:** Docker Desktop, Git.

```bash
git clone https://github.com/MohammadSaqlain124/codeguard-ai.git
cd codeguard-ai
cp infra/.env.example infra/.env
docker compose -f infra/docker-compose.yml up --build
```

Then populate a development dataset:

```bash
cd apps/api && npm run seed
```

| Service | URL |
|---|---|
| API health | http://localhost:4000/health |
| Detector health | http://localhost:8000/health |

Both should return HTTP 200.

Running the tests is covered in `docs/TESTING.md`. Deploying is covered in
`docs/DEPLOYMENT.md`.

## Scope

**In scope:** single-file detection for Python and Java · Layers 1 and 2 in live
scoring, Layer 3 measured offline · the baseline integrity subsystem · faculty
and student dashboards · an Android client · 32 REST routes · quantitative
evaluation of every layer, including the negative results.

**Out of scope:** multi-file or whole-repository analysis · prose or natural
language · keystroke monitoring · any automated disciplinary decision.

## Status

**Built, deployed and measured.** The web app, API, background worker and
detection service are live on the public internet, backed by a managed MongoDB
cluster and a managed Redis instance. The commit that passes the test suite is
the one deployed.

276 automated tests run on every push — 155 in the API and 121 in the detector —
alongside type checking, linting and a production dependency audit. The
evaluation scripts carry a further 30 tests that are run by hand.

Open work: training the transformer model for Layer 3, redesigning Layer 2 to
measure per function rather than per file, and bringing the Android source into
this repository.

See `docs/PROJECT_NOTES.md` for the day-by-day build log and
`apps/detector/measurements/README.md` for how every figure above was produced.

## Team

| Name | Roll No. | Responsibility |
|---|---|---|
| Mohd Saqlain Hussain | BCS2023126 | Lead · platform, API, worker, Layer 1, deployment |
| Vanshika Uppal | BCS2023143 | Behavioural fingerprinting + analytics |
| Trisha Bharadwaj | BCS2023148 | Layer 3 classifier, ablation study, aggregation |
| Shubham Raghav | BCS2023125 | Android client, application management |

**Project Guide:** Mr. Ashish Sharma · Department of CSE, Invertis University

## License

Academic project. Not licensed for production use.
