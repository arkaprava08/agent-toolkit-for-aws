# Step 3b: Local review loop (Local mode)

Run this branch only if `review_mode == "local"`. Skip if `review_mode == "external_tool"`.

Walk the user through records one at a time in chat. Capture their feedback to `<project-dir>/data/hil/local_review_feedback.jsonl` using the canonical row schema in `references/local-review-guide.md` (Step 3b: Captured row schema). Label Studio's export holds the same fields nested per task; Steps 5–8 read either as `references/annotation-summary-guide.md` → Reading the feedback file says.

**3b.0. Check the project directory for an earlier review.**

Run `scripts/review_cycle.py begin` when the user picks local review at the Step 2 checkpoint, before saving the mode, and on every resume; act on its state as `references/local-review-guide.md` → Step 3b: Earlier review in the project directory says. Never start a review into an earlier review's files.

**3b.1. Confirm scope and warn about volume.**

Read the row count from the data file (resolve ARN/S3 if needed).

Tell the user how many records local review walks through and the estimated total minutes (and minutes per record). Ask the user to choose: review the full set, review a subset (e.g. 10 records), or switch to Label Studio.

For auto-labeling input, offer no subset and don't wait here: the Step 2 checkpoint already showed the row count and the mode (`references/auto-labeling-input.md` → What annotators see and answer).

⏸ Wait for user (not for auto-labeling input, above). If they choose a subset, ask how many records. If they switch to Label Studio, follow `references/local-review-guide.md` → Step 3b: Mode switch mid-loop.

Once the scope is set, write the workflow state fields (Step 4) for local mode, before the first record.

**3b.2. Walk records one at a time.**

For each record, display the record and ask the approved annotation questions (from Step 2). Read `references/local-review-guide.md` for the per-record display format, walk order, skip and pause/resume semantics.

⏸ Wait for user response per record. Skips and pauses: `references/local-review-guide.md` → Step 3b: Skip semantics, and Step 3b: Pause and resume.

**3b.3. Capture feedback to JSONL.**

Append one row per reviewed record to `<project-dir>/data/hil/local_review_feedback.jsonl`. The canonical row schema lives in `references/local-review-guide.md` (for auto-labeling input, its Auto-labeling rows); Label Studio's export carries the same fields nested (`references/annotation-summary-guide.md` → Reading the feedback file).

Write the partial JSONL to disk as `references/local-review-guide.md` → Step 3b: Disk write cadence says.

**3b.4. Confirm completion.**

When the loop finishes (or the user stops early and finalizes), report the path `<project-dir>/data/hil/local_review_feedback.jsonl` and the reviewed, skipped and not-started counts, then continue to Step 5 with it as the export path — the user does not need to leave chat.
