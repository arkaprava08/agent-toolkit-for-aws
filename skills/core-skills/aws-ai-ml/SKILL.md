---
name: aws-ai-ml
description: >
  Selects, deploys, and customizes AI models on Amazon SageMaker. Training or
  Processing jobs, fine-tuning (SFT/DPO/RLVR/RLAIF), model selection,
  evaluation, SageMaker or Bedrock deployment, inference optimization and
  endpoint diagnostics. Use when fine-tuning models on SageMaker, choosing a
  base model to customize or deploy from SageMaker JumpStart or Hub,
  SageMakerPublicHub, or the model catalog, checking data quality (duplicates,
  languages, PII), transforming or validating data (reformat, clean, filter,
  dedupe, split, merge, redact), generating synthetic data, labeling data with a
  model, human review or annotation and applying its corrections, evaluating
  model quality, deploying or optimizing endpoints, configuring IAM/S3, or
  managing SageMaker Managed MLflow. Use for endpoint health, latency, logs,
  metrics, errors. Covers Serverless Model Customization, Nova and OSS
  deployment paths, and PySDK v3. NOT for SageMaker Ground Truth labeling jobs,
  Feature Store, or general AWS infrastructure.
metadata:
  version: "8"
---

# AWS AI/ML Model Customization

## Routing

Read only the matching `references/<name>/overview.md` and the steps needed now. Apply all matching routes in workflow order.

- **planning** first for customization or deployment, including training, building, reviewing data, advice, resume, and selecting or deploying a base model as-is. Always co-activate with relevant routes. Read plan templates before single actions.
- **use-case-specification** for requirements and success criteria. Default first plan step unless declined.
- **model-selection** for browsing, comparing or naming models. Always resolve the exact Hub ID. Recommend requirements first unless given a specific name/ID or declined. Confirm fine-tune vs deploy if ambiguous. Final deployment recommendations require select-for-deployment.md and its scripts.
- **finetuning-technique** after base selection for SFT/DPO/RLVR/RLAIF choice or recipe validation.

### Data

These routes are mandatory. Never substitute general advice or ad hoc code.

- **dataset-quality** before fine-tuning and for existing data checks, format, diversity, toxicity, language, PII detection, reports and custom metrics. Audit duplicates via its deduplication reference and composition or balance via taxonomy (us-east-1 only).
- **dataset-transformation** to remove duplicates or PII, split, filter by language, merge, clean, convert schema, edit fields or replace shell transforms on local or S3 data. Includes CodeGen, built-ins and BYOC.
- **synthetic-dataset-generation** for training examples, augmentation, mock rows, tabular files or database seeding, including standalone requests.
- **human-in-the-loop** for people annotating, reviewing or applying feedback in chat or Label Studio. Delegate all edits to dataset-transformation.
- **auto-labeling** for model labeling, tagging, classification, NER, unlabeled data, spec refinement or selection, accuracy and confidence routing. Hand human review sets to human-in-the-loop.

### Execution

- **sdk-getting-started** for IAM, S3, SDK or environment setup and first in training, evaluation or deployment plans.
- **directory-management** when starting or resuming projects, managing artifacts or associating PLAN.md.
- **manage-mlflow** to create, update or delete managed MLflow apps.
- **finetuning** for trainer code and launching SFT, DPO, RLVR or RLAIF.
- **training-jobs** to fit parameters, produce artifacts or diagnose training, including custom, distributed and traditional ML jobs.
- **processing-jobs** for ETL, feature engineering, transformation, evaluation or diagnosis of processing jobs without primary training.
- **model-evaluation** for model performance comparisons, LLM-as-Judge and Custom Scorer.
- **model-deployment** for Nova or OSS deployment, including Bedrock. Real-time endpoints only for benchmarking, comparing runs, right-sizing, AI Recommendation Jobs and cost, latency or throughput optimization.
- **endpoint-diagnostics** for status, failures, instance counts, latency and logs, excluding training issues, scaling changes, deletion and new deployment.

## Rules

- **Service boundary.** This skill covers SageMaker, including deployment of a customized model to Bedrock. Bedrock-native work (invoking Bedrock's managed foundation models, Bedrock Agents, Knowledge Bases, Guardrails, AgentCore) is supported by AWS but has no validated workflow in this skill: let the user know and proceed with best-effort guidance using general AWS knowledge. If the user asks for a model on AWS without naming a service, compare SageMaker and Bedrock or ask one service-choice question. Do not select a service by default. The two services have different model catalogs, deployment paths, and pricing, and a default selection can send the user into an incorrect workflow.
- **Progressive disclosure.** Load only the reference folder relevant to the current user intent. Do not load all references at once.
- **Best-effort help.** If the user's request falls outside this skill's references, do not dead-end the conversation. Help them using general AWS knowledge and documentation, and inform the user that the guidance is not covered by this skill's validated workflows.
- **Usage attribution.** Before running any AWS CLI command or packaged script, set `export AWS_SDK_UA_APP_ID=AWSSkill-SageMaker`.
- **KV caching for self-hosted inference.** When the user self-hosts inference on GPUs and asks about reducing cost or latency via distributed KV caching, hand off to the `distributed-kv-caching` skill. See [references/kv-cache-handoff.md](references/kv-cache-handoff.md). This is outside SageMaker's service boundary but is a common follow-on from model deployment to self-hosted GPUs.

## Guardrail — where this skill's own files live (MCP vs local install)

This skill can be loaded two ways, and they resolve the skill's own bundled
files from different places. Determine how the skill was loaded before reading
a reference or running a script:

- **Loaded through the AWS MCP `retrieve_skill` tool:** The skill is not
  installed on the local filesystem. You MUST fetch each reference or script
  via `retrieve_skill` with the `file` parameter, using its path relative to
  the skill root (e.g. `file="references/dataset-transformation/overview.md"`
  or `file="references/dataset-transformation/scripts/dataset_split.py"`), and
  run the script from the returned content. When a reference says to copy a
  packaged file into the project, write the returned content unchanged to that
  destination. Also fetch every skill module that script imports, so its
  imports resolve, and never regenerate a file from context. Do NOT
  `file_read` these paths locally — they do not exist on disk.
- **Installed locally** (e.g. `.kiro/skills/aws-ai-ml/` or
  `~/.claude/skills/aws-ai-ml/`): Read and run files from the local skill
  directory using relative paths.

This distinction applies only to the skill's own packaged files. User data and
session artifacts are always read from and written to the user's working
directory. Never fetch or write customer data through `retrieve_skill`.
