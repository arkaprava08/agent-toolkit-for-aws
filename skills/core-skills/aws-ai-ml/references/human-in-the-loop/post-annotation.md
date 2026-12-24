# Post-Annotation Loop

Runs after annotation is complete — local-loop finalize or user reports the Label Studio annotation is done. Its triggers ("annotations are done", "apply the annotations", …) are in the human-in-the-loop row of `../../SKILL.md`.

### Step 5: Locate the feedback file

Branch on `manifests/human-in-the-loop.json:human_in_the_loop.review_mode`:

- **`local`** — the feedback file is `local_review_feedback.jsonl` from Step 3b. It already exists. Use it directly without asking.
- **`external_tool`** — export annotations from the Label Studio space with `ls_space_client.py export` to `<project-dir>/data/hil/label_studio_export.jsonl` (`references/setup-example.md`); for an S3 destination, run it once, after the check below, with `--s3-uri`. No user-supplied path is needed, because the skill created the projects. On a resumed session, first name the admin profile (Step 3a.4). Each row has `assigned_profile`, `project_id`, `task_id`, `data` (the task data uploaded in Step 3a.7: the record's fields as uploaded, plus `unique_id`), `annotations` and `attribution` (Step 7). Each annotation has `completed_by_profile`; its `completed_by` and `updated_by` are Label Studio user ids only (no email). Save the export path to the manifest as `annotation_export_path`.

  **S3 copy.** Use the manifest's `export_destination` from Step 3a.4. Its `type`: `local` (or unset) means the local file only; `s3` means the URI is the destination. Run `s3-inspect` with that destination; it writes nothing and returns the object the export will be written to (`object_uri`) and the bucket's `exposure` (`references/label-studio-space.md` → S3 copy of the export).

  Before any S3 write, show the destination, the `object_uri` and the `s3-inspect` result (what to say for each outcome, including a `public` bucket: that section), and ask the user to confirm it, change it, or keep only the local file. Ask even when the destination was chosen earlier in this session: annotation can take days, and the user may want the export elsewhere by now. ⏸ Wait for user.

  A change at any of these pauses is one of the Step 3a.4 choices, checked as there and saved to `export_destination`; then run `s3-inspect` on it and ask this question again before writing.

  Run `s3-check` with the same destination and `--project-dir`, plus `--s3-kms-key-id <key>` when the user named a KMS key at the question above, following that section for what the check writes and records and how to report a problem.

  ⏸ Wait for user (only if the check reports `writable: false`: another bucket in their own account, or local only; a change is handled as above).

  When the check passes, export with `--s3-uri` set to that same destination, `--project-dir`, and the same `--s3-kms-key-id` (every later `export --s3-uri` in this cycle passes the `kms_key_id` of the passing `s3-check` entry in the HIL log; none when it is null), and save the returned `s3_uri` to the manifest as `annotation_export_s3_uri`.

  If `export` exits 5 with `s3_error` in its output, the local export is complete (`out`, `exported_tasks`) but the S3 copy failed: tell the user the local file path and count, and the S3 failure reason from `s3_error`, and ask them to check the bucket and permissions — then re-run `export` with `--s3-uri`, or keep the local file only.

  ⏸ Wait for user (only after an S3 upload failure; a change is handled as above).

Read the feedback data. Do not load the full set if it's large — sample the first 50 records to detect the schema. Identify:

- Which annotation fields were populated (e.g., `corrected_completion`, `issues`, `reviewer_notes` for direct correction). The canonical field names are the ones declared in `<project-dir>/specs/annotation_specification.md`. If the Label Studio export uses different names, surface the discrepancy and ask the user how to map them. For auto-labeling input, the export goes to auto-labeling as it is, with no field renamed (`references/auto-labeling-input.md` → The export).
- Which records are completed vs skipped vs in-progress.

### Step 6: Summarize annotation status

Present a layered summary: coverage and what humans provided. Do NOT propose actions yet. Computation rules are in `references/annotation-summary-guide.md`.

#### 6a. Coverage

Show the total records sent, the annotations submitted (count and percent), the skipped count, and the in-progress or not-started count.

In Label Studio mode, follow this with each annotator's progress from the status check.

#### 6b. What annotators said

Summarize the actual annotator answers. The fields that exist are the spec's Expected Output Fields (`<project-dir>/specs/annotation_specification.md`), named as in `references/local-review-guide.md` → Step 3b: Captured row schema. For auto-labeling's `review.jsonl` or cold-start sample, report the labels that came back and leave the corrected and accepted counts to auto-labeling's fold (`references/post-hil-metrics.md`, Auto-labeling input).

**Records reviewed ([N] records)**

- Records corrected (`corrected_completion` non-empty): [N_corrected]
- Records flagged with `issues` but no correction: [N_flagged]
- Records marked acceptable as-is: [N_accepted]
- Most common issue tags: [top 3 issues with counts]
- 2–3 representative correction examples (which rows and how to show them: `references/annotation-summary-guide.md`)

#### 6c. Continue to the edit plan

After presenting the summary, continue to Step 7, which proposes the edit plan and gets the user's approval before any dataset change. For auto-labeling input, what Step 7 asks is in `references/auto-labeling-input.md` → After the review.

### Step 7: Recommend dataset edits and confirm intent

Propose a concrete edit plan based on what came back. Translate annotation outcomes into row-level operations on the **original** dataset (not on the split files). For auto-labeling input (its review set or cold-start sample), what this step asks, and when it proposes an edit plan at all, is in `references/auto-labeling-input.md` → After the review; the table and the Replace/Remove/Keep lines of the example question below are for the other inputs; the attribution and relabel questions after it apply to auto-labeling input too:

For any input other than auto-labeling's, first check that each answer matches one row of the original dataset (the Step 8 input): `python scripts/record_ids.py join-check <original dataset> <feedback path>` (for local review, add `--reviewed <the reviewed file>`: the local data file, or Step 1's `data/hil/review_records.jsonl` copy), with the dataset's rows written to `<project-dir>/data/hil/step8_input.jsonl` first when it is in S3 or a DataSet. Exit 1 means Step 8 would put one answer on several rows, keep only one of two answers, or couldn't tell which row an answer belongs to: stop before proposing a plan, and never pick a row for the user. When `reviewed_id_mismatch` is true, the reviewed file and the dataset don't have the same id field (only one has ids, or they use `id` and `record_id`), so the answers can't be placed: stop, and ask for a reviewed file and a dataset that both keep the same ids. For `dataset_missing` (dataset rows without an id while other rows have one), ask the user to give every row an id or none (Step 1's rule), because a row number could match another row's id. For `dataset_duplicates` (ids two or more dataset rows share, or the `unique_id` hash of rows identical in full when the answers carry no id, at the rows in `dataset_duplicate_rows`), ask the user to fix the dataset (Step 1's rule). For `feedback_duplicates` (ids two or more answers share, such as answers from an earlier review), show each id's answers and ask which one stands, or review that record again; then keep one answer per id in the feedback file and run the check again. When `unmatched` is not empty, those answers match no dataset row and would be dropped: name them in the plan. When `position_joined` is not empty, those answers join by row number: say so in the plan, and ask the user to confirm the reviewed file is this dataset, unchanged since the review (`references/annotation-summary-guide.md` → Joining annotations to source records); if it isn't, stop and ask for a dataset with ids. Exit 2 is a failed read.

⏸ Wait for user (only if `join-check` exits 1, or `position_joined` is not empty).

| Annotation outcome | Recommended edit |
|---|---|
| Record with `corrected_completion` provided | **Replace** the original `completion` with the corrected version |
| Record whose `issues` include `unfixable` | **Remove** the row from the dataset |
| Record marked acceptable | **Keep** as-is (no edit) |

Recommend the plan as concrete numbers and ask the user to confirm it or change it. Show:

- the rows to replace with the human-corrected completions;
- the rows to remove because annotators flagged them as unfixable;
- the rows kept unchanged;
- in Label Studio mode, the rows whose annotations the user discards, which the user chooses to leave unchanged or remove (auto-labeling's input is relabeled instead, below);
- the net row count of the updated dataset, and the original count.

Say that the user can change which groups are applied (for example, only the replacements, or remove every flagged row even without a correction). Say that the plan is reversible: Step 8 writes a new file, `updated_dataset.jsonl`, and leaves the original dataset unchanged (the one exception, replacing auto-labeling's `labels.jsonl`, keeps a backup: `references/auto-labeling-input.md` → Replace `labels.jsonl`).

In Label Studio mode, the same question also covers every export row whose `attribution` is not empty, and the rows Principle 4 flagged. Show up to 20 of them (task id, assigned profile, who submitted and who last edited — `completed_by_profiles` / `updated_by_profiles` in `attribution_summary` rows, `completed_by_profile` / `updated_by_profile` on each export annotation — and the flags; meanings: `references/label-studio-space.md` → Attribution) and the counts for the rest (from the `export` output's `attribution_summary`, or counted from each export row's `attribution` in a resumed session); the full list is in the export. The user decides, for each shown row or for the whole group (which covers the rows not shown), whether the answers are kept or discarded. There is no default, and the plan is not final until every such row has a decision. When the input is one of auto-labeling's (its `review.jsonl` or cold-start sample, `references/supported-workflows.md` → Notes), the same question also asks, in case any row is discarded, which listed profile relabels the discarded rows: the original annotator, another annotator, or the admin profile. Say why: auto-labeling folds the export into its gold seed and spot-check, which need a trusted label for every row, so discarded rows are relabeled in Label Studio rather than left out; and say that this creates one more project in the shared space, permanent like the others (Step 3a.7). There is no default; take names only from the `profiles` list. What happens to a discarded row comes after the decision is recorded, below.

⏸ Wait for user. Adjust the plan based on their feedback. Loop until they approve.

In either review mode, record the user's decision in the HIL log each cycle, even when nothing was discarded. For auto-labeling input, when this step records nothing: `references/auto-labeling-input.md` → After the review.

```bash
python scripts/hil_log.py write --project-dir <project-dir> --kind approval --step <plan-step or human-in-the-loop-edit-plan> \
  --iteration <iteration or 0> --status approved --fields-json '{"discarded_unique_ids": ["<unique_id>", ...]}'
```

`discarded_unique_ids` lists the `unique_id` of each discarded row's record in Label Studio mode (`[]` when none), and is always `[]` in local review, which discards no answers. When rows were discarded from any input other than auto-labeling's, also add `"discarded_rows": "remove"` or `"unchanged"` (the user's choice in the plan; there is no default). `write` prints the entry's `id`, the `<approval-id>` below. In Label Studio mode, the relabel round (`--relabel-of`), the re-export (`--approval-id`) and Step 8 (`hil_log.py list --id`) read this entry by its `id`.

When rows were discarded from auto-labeling's input, run a relabel round for the profile the user named (commands: `references/setup-example.md`; what each command does: `references/label-studio-space.md` → Discarded rows):

1. Run `setup` for that profile with the export as `--records`, `--relabel-of <approval-id>` (the `id` of the entry just recorded), `--project-dir <project-dir>` and project name `<project-name>-relabel`, saving the output as `<project-dir>/data/hil/ls_setup_relabel_<n>.json`. `setup` records the round in the HIL log, which is where a resumed session finds every relabel round so far.
2. Hand over the link as in Step 3a.8b, and wait for "annotations are done" as there (status checks included, with the round's setup output).
3. Export again with `--approval-id <approval-id>` and every relabel round's setup output so far. If its `discarded` count is not 0, a relabel isn't finished: say which records, keep waiting as in step 2, and export again. Otherwise, if Step 5 also copied the export to S3, repeat that copy for this export, to the same destination with the same `export --s3-uri` and `--s3-kms-key-id` (Step 5): it replaces the earlier S3 object, so S3 doesn't keep the discarded annotations. The user already confirmed that exact object at Step 5, so don't ask again; if `export` exits 4 or reports `s3_error`, act as Step 5 does. Then return to Step 6 with this export: its relabeled rows get the same attribution flags and the same question, and a row discarded again gets another relabel round under the new approval entry.

If a command fails, act on its exit code as described in `references/label-studio-space.md` → Troubleshooting.

When rows were discarded from any other input, export again with `--approval-id <approval-id> --discarded-out <project-dir>/data/hil/discarded_rows.jsonl` (command: `references/setup-example.md`): the export then holds only the kept rows, and the discarded ones are in that file for Step 8. Repeat a Step 5 S3 copy for this export as in step 3 above.

### Step 8: Hand off to dataset-transformation to apply edits

**Hard requirement:** This skill does NOT modify the dataset itself. Hand off to the `dataset-transformation` reference, which this skill activates only here, to apply the human feedback to the dataset. No inline Python, no file edits, no one-off scripts. The one exception is auto-labeling's review set: after `dataset-transformation`'s counts match the plan, this skill moves its output onto auto-labeling's `labels.jsonl` (`references/auto-labeling-input.md` → Replace `labels.jsonl`).

Trigger phrasing (the words "filter", "replace", and "dataset-transformation" must appear):

> "Now I need to **filter rows and replace fields** in the original dataset to incorporate the human feedback. Activating the **dataset-transformation** reference."

For auto-labeling input, whether this step runs, and with which Transformation Spec, is in `references/auto-labeling-input.md` → After the review. Otherwise, provide a Transformation Spec where:

- `input` = the original dataset (e.g., `evaluated_data.jsonl` or the upstream training file)
- `output` = `<project-dir>/data/hil/updated_dataset.jsonl`
- `<feedback path>` = `local_review_feedback.jsonl` (local) or the Label Studio export (`external_tool`); read from `manifests/human-in-the-loop.json`

The single operation instruction tells `dataset-transformation` to apply human feedback from `<feedback path>` to the input by joining each feedback row to one input row with the keys `join-check` checked, as `references/annotation-summary-guide.md` → Joining annotations to source records lists them (the record id; else a Label Studio row's `data.unique_id` against each input row's `record_ids.py` `record_hash`; else a local row's row number), reading each row's fields as `references/annotation-summary-guide.md` → Reading the feedback file says, then for each matched row:

1. If `corrected_completion` is non-empty → REPLACE `completion`.
2. If `issues` include `unfixable` → REMOVE the row.
3. Otherwise → keep the row unchanged.

In Label Studio mode, when Step 7 discarded rows, the feedback path is the export Step 7 wrote with `--approval-id`, which leaves them out, so `dataset-transformation` applies it as it is. For an input other than auto-labeling's, read the approval entry's `discarded_rows` with `python scripts/hil_log.py list --project-dir <project-dir> --id <approval-id> --get discarded_rows`. For `remove`, the spec also tells `dataset-transformation` to remove the dataset rows that the rows in `<project-dir>/data/hil/discarded_rows.jsonl` match, by the same matching as the feedback rows; for `unchanged`, the spec doesn't name that file, and those dataset rows stay as they are. Preserve all other columns. Output JSONL. Have `dataset-transformation` report counts (replaced, removed, kept, discarded, final), where `discarded` is the rows of `discarded_rows.jsonl` (left unchanged or removed), not counted in `kept` or `removed`.

**Do NOT end until `dataset-transformation` has produced `updated_dataset.jsonl` and the reported counts match the plan from Step 7.** (For auto-labeling's review set, that file has since been moved to `labels.jsonl`; `references/auto-labeling-input.md` → Replace `labels.jsonl`.)

In Label Studio mode, when the cycle ends, tell the user that the app keeps running and is billed until they stop it, that the space's storage is billed until the space is deleted, and how to do both (`references/label-studio-space.md` → Stopping and cleaning up).

---
