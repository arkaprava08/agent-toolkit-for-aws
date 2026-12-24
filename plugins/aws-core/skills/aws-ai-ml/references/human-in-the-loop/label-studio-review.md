# Step 3a: Set up Label Studio (Label Studio mode)

Run this branch only if `review_mode == "external_tool"`.

This step writes the annotation specification, then connects to the **Label Studio app** running in a SageMaker Studio shared space (which space: `references/label-studio-space.md` → Which space), splits the records across annotator user profiles, and creates one project per annotator.

The skill does not install or patch Label Studio. The user launches the Label Studio app from its icon in SageMaker Studio, or the skill creates the space or starts its app once the user chooses that at Step 3a.3; the skill never stops the app or deletes the space. All Label Studio calls go through `scripts/ls_space_client.py`, which runs wherever the agent runs, using the caller's AWS credentials. Read `references/label-studio-space.md` for how the connection works, the IAM it needs, presigned deep-links, and troubleshooting.

#### Step 3a.1: Resolve project name

Have a project name before writing the spec or creating projects: every Label Studio project title is built from it, and those projects are permanent.

If `ProjectName` was provided in the input context, use it directly. Otherwise ask the user for a short name for the annotation project (e.g. `fill-missing-outputs`, `response-authoring`).

⏸ Wait for user (only if ProjectName was not provided in input). Step 3a.2 needs the project name.

#### Step 3a.2: Write annotation specification

Read `references/annotation-spec-template.md` for the full template, file location, authoring rules. Use the project directory if one exists; otherwise load the `directory-management` reference.

Write the spec from the approved questions (Step 2) and the resolved project name to `<project-dir>/specs/annotation_specification.md`. It contains [N] records from [data path] and the approved question set. The spec only records values the user already approved; Step 3a.7's confirmation covers it with the label config before anything is created. On the spec-only path (`references/supported-workflows.md`, Workflow D), which stops before Step 3a.7, first summarize the project name, the data file and record count, and the approved questions, and get the user's OK.

⏸ Wait for user (spec-only path).

#### Step 3a.3: Find the Label Studio shared space

Find the space as below; never guess one. Every later command needs the space's domain and name, and a guessed space could be someone else's.

Run `ls_space_client.py discover` (exact commands for every subcommand: `references/setup-example.md`). It looks in every InService domain for the domain's Label Studio space, a **shared** space found by its image, not its name (`references/label-studio-space.md` → Which space), and checks that its app is InService. If the manifest already has `label_studio.domain_id` and `space_name`, pass them. Use the endpoint stage where the space is found (`references/label-studio-space.md` → Endpoint stage).

- **Exit code 2, "Label Studio isn't available in `<region>`"** — the region has no Label Studio image, so neither launch choice below can work. Tell the user, and offer one of the regions the message names or local review (Step 3b).
- **Exit code 2, "scripts/label-studio-images.json can't be read or is incomplete"** — the skill's own image table is damaged, so neither launch choice below can work either. Tell the user to restore that file (`references/label-studio-space.md` → Troubleshooting); offer local review (Step 3b) meanwhile.
- **Exit code 2 (`SpaceNotFoundError` or `AppNotRunningError`)** — there is no running Label Studio space. Tell the user it wasn't found running in `<region>`, and name each space in the output's `not_running` with its domain and `app_status`. Then ask the user to choose how it gets launched and, when `not_running` lists more than one space, which one:
  - **From SageMaker Studio:** they open Studio, click the **Label Studio** app icon and wait until Label Studio opens in their browser. Re-run `discover` once they say it's up.
  - **By the skill:** for a space in `not_running`, the skill starts its app (`start`). Otherwise it creates the space and starts its app (`create`, Step 3a.3b). In that case, include in this question the domain to create it in: ask the user to pick one of the `domains` entries with `default_space_role: true`, or name it when there is only one. A `domains` entry with `error` instead could not be read: name it as not checked, and don't offer it. If no entry has a role, the skill can't create the space: tell the user what `references/label-studio-space.md` → Troubleshooting says for `DomainNotReadyError`.

  Tell the user what launching by the skill does, what it costs and what stopping it undoes, as `references/label-studio-space.md` → Creating or starting the space says, including, for a space to start, that `start` replaces a `Failed` app. Ask the user whether to wait for the app (up to about 5 minutes per wait) or return at once (`--no-wait`, for `start` and `create` alike), with a later `discover` showing when it is running.

  ⏸ Wait for user. Run `start` or `create` only if the user chose the skill. For `start`, this answer is the approval: run it, with `--replace-failed-app` when its `app_status` is `Failed`, then `discover` again. For `create`, continue to Step 3a.3b.
- **More than one space found** (in different domains) — surface each as space name, domain name and domain id, and ask which space to use. Say these are the spaces found in the domains the current credentials can access.

  ⏸ Wait for user.

- **One space found** — tell the user its space name and which domain it is in, found among the domains the current credentials can access, and continue.
- **`skipped_domains` is not empty, or the exit-2 message names domains that could not be fully checked** — name those domains to the user as not fully checked (include them in the space question when asking one); what each entry means and what the user can do: `references/label-studio-space.md` → Troubleshooting.

Save `region`, `domain_id`, `domain_name`, `space_name`, `space_url` (and `endpoint_url` for a non-prod stage) to `manifests/human-in-the-loop.json:human_in_the_loop.label_studio` right away.

#### Step 3a.3b: Create the Label Studio space (only when the user chose the skill and no space exists)

Gather these for one checkpoint (commands: `references/setup-example.md`, 3a.3):

- **Owner:** run `profiles --domain-id <domain-id>` and ask which listed profile is the user's own, showing `caller_arn` next to the list. This is the admin profile of Step 3a.4, and it owns the space. There is no default.
- **Storage:** write the records to annotate as JSONL (the same file Step 3a.7 uploads) and run `estimate-storage` on it. Tell the user the default size (`references/label-studio-space.md` → Creating or starting the space), the `estimated_gb`, and the domain's `max_ebs_gb` from `discover`, and that they can choose a larger size in whole GB. The volume can be enlarged later but never shrunk (`references/label-studio-space.md` → Operating limits).
- **What gets created:** the settings in `references/label-studio-space.md` → Creating or starting the space, in the chosen domain, with the owner above, which can't be changed later. The skill can check that these credentials open the space as that profile only once the space exists (Step 3a.4). The space stays after this cycle, because the skill never deletes it.

At the same checkpoint, say what it costs and what can be undone, as `references/label-studio-space.md` → Creating or starting the space says (What it costs): the app's `ml.t3.medium` is billed while it runs, the storage until the space is deleted, and stopping the app keeps every project.

⏸ Wait for user. Then run `create` with the domain, the admin profile, `--ebs-gb` and, if the user chose it, `--no-wait`. Save the coordinates in its `space` to the manifest, as Step 3a.3 says for a found space. If `created_space` is null, a Label Studio space already existed (or appeared meanwhile) and was reused as it is: tell the user, with its own volume (`references/label-studio-space.md` → Creating or starting the space). If its output has `unused_space`, tell the user what `references/label-studio-space.md` → Creating or starting the space says about it. On a non-zero exit, act on `references/label-studio-space.md` → Troubleshooting. Save `admin_profile` to the manifest. If its `app_status` is `Failed` (it found an existing space whose app failed), ask the user whether to replace the failed app: that deletes it (the space and its projects are kept) and starts a new app, billed while it runs.

  ⏸ Wait for user. Run `start --replace-failed-app` on that space only after they approve. If they decline, offer the Studio launch of Step 3a.3 or local review (Step 3b).

#### Step 3a.4: Confirm the user's profile and choose annotators

Run `ls_space_client.py profiles` to list the domain's user profiles. The skill acts in Label Studio as the **admin profile**, the user's own SageMaker user profile: it creates the projects, imports the tasks and reads the exports as that profile, and Label Studio records them under it.

- **Ask** which listed profile is the admin profile, showing `caller_arn` (the AWS identity running the skill) next to the list, in the same question as the annotators and the destination below. There is no default: don't preselect the space owner (`owner_profile` is shown for information only). If the user named it at Step 3a.3b, don't ask again; check it as below.
- **Check** the named profile with `profiles --admin-profile <profile>` before saving it. `ok: true` means only that these credentials can presign the profile, not that it is the user's own; the user's answer is what identifies them.
- **On `ok: false`**, tell the user these credentials can't open the space as that profile (`error` is `NotADomainProfile` for a name not in the list, otherwise the AWS denial: their role doesn't allow `sagemaker:CreatePresignedDomainUrl` on that profile), and ask again for the profile only; the other answers stand.
- **If none of the listed profiles is the user's**, Label Studio mode can't continue: offer to wait while the user, or their domain's administrator, adds a user profile for them to this domain ([CreateUserProfile](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateUserProfile.html); the skill doesn't create profiles), then list the profiles again once they say it's done; or switch to local review (Step 3b).
- **On a resumed session**, before `status` or `export`, say "Acting in Label Studio as `<admin_profile>`".

If the annotation spec or `manifests/human-in-the-loop.json` already names annotator profiles, confirm them against this list. Otherwise show the user every profile from the output, naming the domain, and ask which profiles should annotate. Say that the [N] records will be split evenly, one project per annotator.

Also ask where the finished annotations should go: local only (the default), or an existing bucket in their account, given as an S3 URI or found by searching bucket names (`references/label-studio-space.md` → S3 copy of the export). The skill does not create buckets; a user with no bucket keeps the local file. If the input or the manifest's `export_destination` already gives one, show it in this same question and ask the user to confirm or change it; don't skip the question. For an existing bucket, check it right away as that section describes, and ask again if the check fails.

Sizing matters here: there is a concurrency ceiling on simultaneous annotator saves. Check the annotator count against it and say so before anything is created; the user may still choose more. For the figure, the instance-size caveat, and the rest of the limits, see `references/label-studio-space.md` → Operating limits.

⏸ Wait for user. Only accept names from the list. An annotator's Label Studio account is created automatically the first time they open their link.

Save `admin_profile`, `annotators` and `export_destination` to the manifest. `export_destination` is `{"type": "local"}`, `{"type": "s3", "uri": "<the S3 URI the user gave: bucket, prefix or full key>"}` (`s3://<bucket>` for one picked from the search); unset means local.

#### Step 3a.5: Build the label_config from the question schema

Translate the approved annotation questions (from Step 2) into a Label Studio `label_config` XML string. Use `references/label-config-templates.md` for the mapping table, and write it to `<project-dir>/specs/label_config.xml`. For auto-labeling input, build it as `references/auto-labeling-input.md` → What annotators see and answer says: the answer control is named after the prediction field, and the blind-review rule applies (`references/local-review-guide.md`, Step 3b).

The user reviews the result on the first created project (Step 3a.8a). Show the XML if they ask for it.

#### Step 3a.6: Check for existing projects

Run this check before creating projects. Projects are permanent and the skill never deletes them, so a second setup for the same name and annotators leaves duplicate projects in the shared space.

If `manifests/human-in-the-loop.json:human_in_the_loop.label_studio.assignments` already holds projects for the same `project_name` and the same annotators, ask whether to reuse them or start fresh.

⏸ Wait for user. If "reuse", skip to Step 3a.8 with the saved assignments. If "start fresh", continue to Step 3a.7. New projects get a new run-id suffix. The skill never deletes projects: the old ones stay in the space, visible to everyone who opens Label Studio there, until the user deletes them in Label Studio.

If there are no saved assignments for this project name and annotator set, continue to Step 3a.7 without asking.

#### Step 3a.7: Create the projects

Before running `setup`, summarize what it will create and get the user's OK: the project name, the record count and how many records each annotator gets, the annotators, the admin profile, the questions and choices in `label_config.xml` (offer to show the XML), the fields annotators will see (when the config uses `<HyperText>`, ask whether that HTML is trusted: `references/label-config-templates.md` → HyperText), and the export destination. Say that the projects are permanent and visible to everyone who opens Label Studio in the space.

⏸ Wait for user. A change goes back to the step that collected that value; a new project name or annotator set also goes through Step 3a.6 again. When Step 3a.8a sends you back here after a label-config change, show only what changed. Re-running `setup` with the same values after a failure (as Troubleshooting allows) needs no new OK.

Write the records to annotate as JSONL, then run `ls_space_client.py setup` with the admin profile, annotators, project name, label config and records, saving its output with `--out <project-dir>/data/hil/ls_setup.json` (`references/setup-example.md`). For auto-labeling input, also pass its input fields as `--data-fields`, its hidden fields (when the hand-off spec names them) as `--hide-fields`, and its id field as `--id-field` (`references/setup-example.md`), so each task keeps the record's `id` and id field, `unique_id` and the input fields only (the blind-review rule in `references/local-review-guide.md`, Step 3b). For auto-labeling's `review.jsonl`, the records file holds the rows Step 1 checked, in a shuffled order (`references/local-review-guide.md`, Step 3b), so every annotator gets a mix.

Records are split evenly in file order (project sizes differ by at most one). With fewer records than annotators, `setup` exits 4 without creating anything; ask the user to choose fewer annotators. Always use the project titles from the output — never rebuild them, and don't ask the user for a shorter project name; the script fits titles to Label Studio's limit itself (`references/label-studio-space.md` → Assignment model). Save `run_id` and `assignments` from the output to `manifests/human-in-the-loop.json:human_in_the_loop.label_studio` (fields: `references/label-studio-space.md` → Manifest).

If stdout has `"partial": true` (`SetupPartialError`), at least one project was created before the failure (a failure before the first project is a plain error, handled below). Save those `assignments` anyway, tell the user which profile failed and why, and ask whether to retry from scratch (a new run id; the partial projects are left in place) or continue with the created projects only.

⏸ Wait for user (partial setup only).

Once `setup` succeeds (or a partial setup's projects are kept), write the workflow state fields (Step 4) for Label Studio mode.

If the command fails, show the user the error message and act on its exit code as described in `references/label-studio-space.md` → Troubleshooting. Retry once only where that section says to retry (for example Label Studio unreachable, after the user confirms the app loads, or a throttling or network error); those failures come before any project is recorded. After `OutputWriteError` the projects already exist: save the stdout JSON as `<project-dir>/data/hil/ls_setup.json` and do not re-run `setup`.

#### Step 3a.8: Review the UI, then return the links

Show the user, for each annotator, the project `title`, `task_count` and `url` from `assignments` in the setup output (its `markdown` field is one ready rendering). URL format: `references/label-studio-space.md`.

##### 3a.8a — ⭐ Suggest a UI review before sharing links

Recommend that the user opens their own project link (or the first annotator's) and clicks through a couple of tasks before sending any links — the question wording and the fields shown read differently when you are the one answering. If they ask for changes (questions, choices, fields shown), update `label_config.xml` and run Step 3a.7 again with "start fresh"; nobody has been invited yet, and the earlier projects stay in the space.

##### 3a.8b — Hand annotators their way in

⭐ **Tell the user the two ways each annotator can reach their project, and what each requires:**

1. **Project link (above)** — the annotator signs in to SageMaker Studio as their own user profile and opens the `<space-name>` space (or clicks the Label Studio icon), *then* opens the link. Label Studio signs them in automatically.
2. **Presigned deep-link** — signs in as the annotator's SageMaker user profile and lands **straight in their labeling project**, with no manual Studio sign-in. It is minted one per annotator, when that annotator is ready, either by **the annotator themselves** or by **the user on their behalf**. ⭐ **Which one they pick changes the project creator's IAM policy, so take the choice and the permissions each option needs from `references/label-studio-space.md` → IAM.** Present the `aws sagemaker create-presigned-domain-url` command from `references/label-studio-space.md` → Presigned deep-links (an AWS CLI command the user or the annotator runs, not an `ls_space_client.py` subcommand; that section also covers its expiry and handling), filled in with each annotator's profile and project id; the agent presents it and never runs it or pastes the URL.

End by telling the user how to go on: when annotation is complete, they say **"annotations are done"** (that exact phrase is the trigger for Step 5); and at any time they can ask **"check current annotation job status"** to see how many records have been reviewed.

⏸ This skill pauses until the user reports annotation is complete (Post-Annotation Loop, Step 5).

**Checking job status while paused.** While paused here, the user may type **"check current annotation job status"** (or similar — "how's the annotation going", "job status") at any time. When they do (on a resumed session, first name the admin profile, Step 3a.4), run the `status` command from `scripts/ls_space_client.py` (`python scripts/ls_space_client.py status` with the space coordinates, the admin profile and `<project-dir>/data/hil/ls_setup.json`; see `references/setup-example.md`) and report per-annotator progress **without leaving the pause** — a status check must not be read as the "annotations are done" trigger, because that trigger is the only thing that advances the skill to Step 5 and reporting progress is not the user declaring the work finished.

Build the report as `references/label-studio-space.md` → Status report says.

After reporting progress, make clear the skill is still paused and that only "annotations are done" advances it.
