# GitHub Actions Lab

Seven workflows, each isolating one piece of GitHub Actions, built against a minimal Python app so the pipeline has something real to run.

## Mental model

A workflow is a YAML file that runs when an event happens.

```
event  ->  jobs  ->  steps
```

- **Workflow**: a YAML file in `.github/workflows/`. That path is fixed. GitHub only scans there.
- **Event**: what triggers it. Push, pull request, manual, schedule.
- **Job**: a unit of work, running on a runner. Jobs run in parallel unless you say otherwise.
- **Runner**: the machine the job executes on. It starts empty, which is why `checkout` is almost always step one.
- **Step**: either a shell command (`run`) or a prebuilt action (`uses`).

## Contents

```
.
├── .github/workflows/
│   ├── 01-hello.yml            # workflow anatomy
│   ├── 02-build.yml            # a real CI pipeline
│   ├── 03-triggers.yml         # controlling when things run
│   ├── 04-secrets.yml          # secrets and env vars
│   ├── 05-matrix.yml           # parallel builds across versions
│   ├── 06-jobs-artifacts.yml   # job ordering and passing files
│   └── 07-aws-oidc.yml         # keyless AWS auth
├── app.py
├── test_app.py
└── requirements.txt
```

---

## 01: Hello World

Workflow anatomy. The four required parts are `on` (the event), `jobs`, `runs-on` (the runner), and `steps`.

Also covers `run` for shell commands, the `|` block for multi-line scripts, and the context variables GitHub injects into every run automatically: `$GITHUB_REPOSITORY`, `$GITHUB_REF_NAME`, `$GITHUB_ACTOR`.

## 02: Build and Test

The shape most CI pipelines follow, whatever the language:

```
checkout -> setup runtime -> install dependencies -> run tests
```

This is also where `uses` shows up. `run` executes your own shell command. `uses` calls a prebuilt action. `with` passes that action its inputs.

`actions/checkout@v4` clones the repo onto the runner. Skip it and nothing else works, because the runner is a blank machine until you put something on it. `actions/setup-python@v5` installs the runtime, version passed via `with`.

Break the assertion in `test_app.py` and push. The run goes red and the pipeline stops. That gate is the entire point of CI.

## 03: Triggers

| Trigger | Use |
|---|---|
| `push` | CI on commits. Narrow it with `branches` and `paths`. |
| `pull_request` | Gate PRs before they merge. |
| `workflow_dispatch` | Manual "Run workflow" button, with optional `inputs`. |
| `schedule` | Cron. Nightly jobs, cleanup. |

The `paths: ["**.py"]` filter means a README-only change won't trigger anything. Worth knowing when a workflow appears not to fire: it may be working correctly.

`workflow_dispatch` inputs render as a form in the UI, honoring `required` and `default`. `${{ github.event_name }}` reports which event fired the run. The `${{ }}` syntax is GitHub's, evaluated before the shell ever starts.

Cron here is always UTC. 2 AM UTC is 7:30 AM in Mumbai.

## 04: Secrets and Environment Variables

| | `env` | `secrets` |
|---|---|---|
| For | Non-sensitive config | Tokens, passwords, keys |
| Lives in | The YAML file | Repo settings, encrypted |
| Visible in code | Yes | No |
| In logs | Printed | Masked as `***` |

`env` works at workflow, job, or step level, and the narrower scope wins.

Secrets come in through `${{ secrets.NAME }}`, scoped to the one step that needs them via a step-level `env` block. This workflow prints `${#MY_TOKEN}`, the bash string length, instead of the value. It proves the secret loaded without putting it in the logs.

For AWS, don't store keys as secrets at all. See 07.

## 05: Matrix

A for-loop over a job.

```yaml
strategy:
  matrix:
    python-version: ["3.10", "3.11", "3.12"]
```

One job definition becomes three parallel jobs, each reading its own value with `${{ matrix.python-version }}`. Without it you'd copy-paste three near-identical jobs differing by one line. Add `"3.13"` to the array and you get a fourth run for free.

Useful for language versions, operating systems, database versions, or building `amd64` and `arm64` images.

## 06: Jobs and Artifacts

Two facts drive this one.

Jobs run in parallel by default, so `needs: build` is what makes `deploy` wait. If build fails, deploy is skipped entirely.

And each job gets its own runner. A file created in `build` does not exist in `deploy`. Different machines. Artifacts bridge that: `actions/upload-artifact` stores it, `actions/download-artifact` picks it up downstream.

```
build (VM 1)                 deploy (VM 2)
  create file                  waits on: needs
  upload artifact  ────────►   download artifact
                               use the file
```

The run graph draws build and deploy connected in sequence rather than side by side. That line is `needs` doing its job.

## 07: AWS Authentication via OIDC

Storing long-lived AWS access keys as repo secrets gives you standing credentials that never expire, need manual rotation, and hand an attacker persistent account access if they leak.

OIDC removes the keys. GitHub proves its identity to AWS at runtime and gets short-lived credentials back.

```
workflow runs
  -> GitHub issues a signed OIDC token identifying the repo
  -> aws-actions/configure-aws-credentials sends it to AWS STS
  -> STS validates the provider and the trust policy
  -> returns temporary credentials for the IAM role
  -> they expire shortly after the run
```

The workflow needs this, or OIDC fails:

```yaml
permissions:
  id-token: write
  contents: read
```

AWS needs three things set up once:

1. Register GitHub as an IAM OIDC identity provider (`token.actions.githubusercontent.com`).
2. Create an IAM role whose trust policy allows that provider, scoped to the specific repo (`repo:owner/name:*`). Without the scoping, any repo on GitHub could assume your role.
3. Attach least-privilege permissions to the role.

This workflow fails at the credentials step without that setup, which is expected here. The role ARN is a placeholder.

---

## Notes

The `.github/workflows/` path and the `.yml`/`.yaml` extension are fixed. Rename either folder and GitHub silently ignores everything in it. File names, the `name:` field, job names, and step names are all yours.

Indentation is nesting. Spaces only, never tabs. A `-` marks a list item. Comments are safest inline or at clean breaks between sections. A `#` wedged at column zero inside a nested block will bite you.

Validate before pushing:

```bash
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/05-matrix.yml')); print('OK')"
```

A run that fails in 0s with no jobs executed is a YAML parse error, not a test failure. The Actions tab shows an empty graph and a red X with nothing under it.

## Not covered here

- **Caching** (`actions/cache`) keyed on a lock file hash, to skip redundant dependency installs.
- **Reusable workflows** (`on: workflow_call`) so several repos share one pipeline definition.
- **Composite actions** bundling steps into one reusable action.
- **Self-hosted runners** for jobs that need private VPC access or specific hardware.
- **Conditionals** (`if: github.ref == 'refs/heads/main'`) to gate deploys by branch.

## Where this goes

On push: checkout, lint and test, build the Docker image, push to ECR authenticating via OIDC, deploy. Tests gate the deploy. Production only from `main`. Failures notify.