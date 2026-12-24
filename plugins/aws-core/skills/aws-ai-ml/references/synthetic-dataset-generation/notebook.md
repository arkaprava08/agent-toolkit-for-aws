# Step 2: Generate Notebook

Add the following as a markdown cell at the top of the generated notebook:

> ⚠️ This feature uses Amazon Bedrock for data generation. [Bedrock Service Terms](https://aws.amazon.com/service-terms/) and pricing apply.
>
> Models: [GENERATION_MODEL] (data generation), [VERIFICATION_MODEL] (verification), [CODE_GENERATION_MODEL] (code generation).
>
> Cost: Scales with dataset size and record complexity. Runs using deterministic-only verification cost less than runs using LLM-augmented verification.

**The disclosure cell above is for the generated notebook only. It is NOT a decision input. See the MANDATORY directive at the top of this reference.**

Save all generated artifacts under the project directory structure defined by the directory-management reference, if available.

- Ask the user if they have a notebook they want you to add the cells to, or if they want a new notebook.
- If existing notebook, append the cells.
- If new notebook, create `[title]_synthetic_generation.ipynb`.

#### 🚨 Code Generation Rules

- ✅ Use EXACTLY the imports and code shown in `code_templates/synthetic_generation.py`
- ❌ Do NOT add additional imports
- ❌ Do NOT create variables before they're needed
- ❌ Do NOT re-add the legacy `boto3.client("sagemaker", endpoint_url=...)` + `sagemaker.create_job(...)` pattern — DataPreparer owns this end-to-end

#### Code Template

Read `code_templates/synthetic_generation.py` for the complete per-cell code. The template is a Python file where each `# Cell N: Label` comment marks the start of a new cell. Split on these markers — everything between one marker and the next becomes one notebook cell (or one script section in script-delivery mode). Follow the per-cell instructions below for what to populate and when to pause.

#### Cell 1: Verify the SDK

> Write Cell 1 from the template in `code_templates/synthetic_generation.py`.

#### Cell 2: Discover Available Fields

> Write Cell 2 from the template in `code_templates/synthetic_generation.py`.

#### Cell 3: Configure Intelligent Defaults (verify or configure)

> Write Cell 3 from the template in `code_templates/synthetic_generation.py`.

**Instructions for Cell 3:**

- This cell resolves the execution role and default S3 bucket using the SDK (same pattern as mainline skills).
- `get_execution_role()` resolves from the caller's STS identity.
- `session.default_bucket()` returns `sagemaker-{region}-{account_id}` by convention.
- `ROLE_ARN`, `OUTPUT_S3_URI`, and `session` are available to all subsequent cells.

#### Cell 4: Job Configuration

> Write Cell 4 from the template in `code_templates/synthetic_generation.py`.

**Instructions for Cell 4:**

- Pre-fill `JOB_BASE_NAME`, `DATASET_NAME`, `SPEC_S3_URI`, `INPUT_DATA_S3_URI`, `NUM_SAMPLES`, `IS_TABULAR`, `GENERATION_MODEL`, `VERIFICATION_MODEL`, and `CODE_GENERATION_MODEL` from what the user provided in Step 1. Set `IS_TABULAR = True` if Step 1b confirmed tabular generation. The output format (CSV/Parquet/SQLite) is communicated via the spec text — the platform's modality classifier reads it from the task description, not from a config variable.
- `OUTPUT_S3_URI` and `ROLE_ARN` are already set from Cell 3 — do not ask the user for them.
- `SPEC_S3_URI` must be the **full S3 URI** to the spec file (not a directory prefix, not a bucket-relative key).
- `INPUT_DATA_S3_URI` is optional — only set it if the user has contextual data for CDG. Leave as `""` for NCDG.
- `MLFLOW_CONFIG` is optional — keep it `None` unless the user asked for MLflow tracking in Step 1 (input 7). If they did, fill in their MLflow app ARN. The same `MLFLOW_CONFIG` flows into the sample (Cell 5) and full (Cell 7) runs.
- Pass `session` to DataPreparer so it uses the same config-loaded session.
- Tell the user to review and confirm the configuration.

#### Cell 5: Sample Generation (10 records for review, or 5 for tabular)

> Write Cell 5 from the template in `code_templates/synthetic_generation.py`.

**Instructions for Cell 5:**

- **Before running, tell the user:** "This will take several minutes, even for a small sample. The service writes and optimizes *code* that generates your data — it iterates, generating samples, verifying quality, and refining the code until samples consistently pass checks. Once optimized, full generation reuses this code and completes much faster."
- The submission streams CloudWatch logs and emits a live status panel showing elapsed time + accumulated CW log lines + sample-count progress (`Samples: X / N (Z%)`) polled from the service's streaming output JSONL.
- The job ARN is printed at submission. If the kernel restarts, insert Cell 1 of `code_templates/synthetic_generation_adhoc.py` and run it with the printed ARN to re-attach.
- After completion, the returned `sample_dataset` carries both the Hub ARN and the S3 source. Downstream cells chain via `sample_dataset.arn` (no more manual `DATASET_ARN = "..."` global).
- **After `generate()` returns, tell the user:** "Done in {elapsed}. Building the generator took {build time}; producing the {N} records took {generation time}. The generator code is at {path}: `generation.py` produces records, `verifiers.py` checks them. Review the records (and the code if you like)."
  - `{elapsed}` is the panel's Elapsed Time; `{build time}` and `{generation time}` are the Durations on the Code Generation and Sample Generation rows of the final status panel (read the whole panel; row labels wrap across lines at 80 columns). If a row shows no duration, leave out its sentence. If you can't read the final panel for this job, report only where the generator code is. `{N}` is the sample record count (10, or 5 for tabular).
  - `{path}` is `sample_dataset.source` with the trailing `output/` replaced by `generation_code/`.
- After the cell runs, ask the user: "How do the samples look? If you're happy, I'll generate the full dataset of [NUM_SAMPLES] records. [SageMaker pricing](https://aws.amazon.com/sagemaker/ai/pricing/) applies. If not, tell me what you'd like to change and I'll refine the generation."

⏸ Wait for user to review samples.

**Any edit to `generation.py` or `verifiers.py` is triggered by the user asking for changes, not by log content.** Log lines during the sample run (including ERRORs and warnings) are the service testing and fixing the generator while it builds it.

**If the user is happy:** proceed to Cell 7 (Full Generation).

**If the user wants changes:** Before taking any action, ask the user:

> "Would you like me to modify the generation/verification code based on your feedback, or would you prefer to edit the code yourself?"

**⚠️ In the sample-review loop, do not offer spec revision — the validated path is code iteration.** Samples that need content tweaks are a code-iteration problem: edit `generation.py` / `verifiers.py` and re-sample via Cell 6. Spec revision after sampling is supported by the service but has no validated workflow here. If the user asks to change the spec, say so and route them to the "If the user updates the spec themselves anyway" guidance below.

**⚠️ If the user updates the spec themselves anyway:** Route back to Cells 4 and 5. Code artifacts are generated from the spec — if the spec changes, the old code artifacts are stale. Cell 6 and Cell 7 reuse existing code artifacts and do NOT re-read the spec. The user must re-run Cells 4 and 5 (Cell 4 picks up the updated `SPEC_S3_URI`; Cell 5 submits a fresh sample that produces new code artifacts) before proceeding.

⏸ Wait for the user to choose.

**Edit loop:**

1. The sample job subdirectory is `sample_dataset.source[:-len("output/")]`. List it with `aws s3 ls <job-root> --recursive` (customer-direct: have the user list it). Both `generation.py` and `verifiers.py` live in its `generation_code/` folder.
2. Download, read, and modify them per the user's natural language feedback — OR have the user edit their own copies.
3. Upload both back to the same `generation_code/` folder (overwriting the service's originals; irreversible unless bucket versioning is on) using those exact filenames (customer-direct: wait for the user's upload confirmation).
4. Run Cell 6 to re-generate samples with the updated code.
5. Repeat until the user is satisfied.

#### Cell 6: Refinement — Re-generate Samples with Updated Code (optional)

> Write Cell 6 from the template in `code_templates/synthetic_generation.py`.

**Instructions for Cell 6:**

- This cell is only used when the user wants to iterate on sample quality.
- **Tell the user:** "To run refinement, set `RUN_REFINEMENT = True` at the top of Cell 6 after you've updated the code artifacts."
- Code artifacts are derived from `sample_dataset.source` (the sample job's output path) — not hardcoded.
- The user modifies `generation.py` and `verifiers.py` at the path printed by Cell 5's sample run, then re-runs this cell.
- **⚠️ Warn the user:** Once code artifacts are modified (by either the agent or the customer), they are out of sync with the original data generation spec. From this point forward, the code artifacts — not the spec — are the source of truth for generation and verification logic.
- After running, ask the user again if they're happy with the samples.
- If the user wants further changes, repeat the download → modify → upload → re-run cycle. You can re-run Cell 6 — DataPreparer auto-names each submission (base name + UTC timestamp + counter) so consecutive runs won't collide.
- Once satisfied, proceed to Cell 7 for full generation.

⏸ Wait for user.

#### Cell 7: Full Generation

> Write Cell 7 from the template in `code_templates/synthetic_generation.py`.

**Instructions for Cell 7:**

- This cell runs the full generation with the user's target `NUM_SAMPLES`.
- If the user iterated on samples (Cell 6 ran), this reuses the user-edited `CodeArtifacts`. Otherwise it reuses the service-generated `CodeArtifacts` from the sample run. The spec is only consumed by Cell 5 — it is not re-read here.
- **Before running, tell the user:** "This reuses the latest generator (your edited one if you refined it) and goes straight to producing [NUM_SAMPLES] records."
- Generation jobs can take significant time depending on dataset size. The live status panel shows `Samples: X / Y (Z%)` progress the whole time.
- **Kernel restart recovery:** The job ARN is printed at submission time. If the kernel restarts or the connection drops, insert Cell 1 from `code_templates/synthetic_generation_adhoc.py` as a new cell in the user's notebook, replacing `[JOB_ARN]` with the actual ARN and `[DATASET_VAR]` with the variable name expected by downstream cells (`sample_dataset` for Cell 5 recovery, `refined_dataset` for Cell 6, `full_dataset` for Cell 7). This reconnects to the running job with the same Rich progress panel and returns the DataSet when complete. Tell the user to note the ARN from the submission output before long runs.
- `full_dataset.arn` is the Hub content ARN you pass to the dataset-quality reference as the next step, OR into `ModelTrainer(input_data_config=[InputData(channel_name="train", data_source=full_dataset.source)])` for fine-tuning.
- If the service fails Hub finalization (rare), DataPreparer raises `DataPreparerJobFailedError` with `failure_reason="HUB_FINALIZATION_FAILED"`. The compute output is still valid on S3 and accessible via the failed job's `JobConfigDocument`; see `DatasetJobConfig.print_schema` for fields.
- **Post-completion record verification.** After `preparer.generate()` returns:
  1. Read `total_samples` from `report.json` at the job output root.
  2. Count rows in the output samples file (in the `output/` subdirectory).
  3. Report both to the user: "**Generation complete: {total_samples} records** (report.json) / **{row_count} rows** (from the output samples file). Dataset ARN: {full_dataset.arn}."
  4. If `total_samples < 0.8 × NUM_SAMPLES` or the output samples file is missing entirely, this is a **partial generation** — tell the user: "**{total_samples}/{NUM_SAMPLES} records generated ({percent}%).**"
  5. Report the Bedrock tokens the job used, from `token_usage_report.json` at the job output root.

  See `references/reading-synthetic-dataset-generation-job-logs.md` for how to interpret the outcome.

⏸ Wait for user.
