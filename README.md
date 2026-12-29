# Deploy to Rigbox

Deploys a repository to its Rigbox workspace. GitHub vouches for the repository, and Rigbox gives the job a credential for that one workspace, so no Rigbox key or SSH key is stored in GitHub.

To deploy an environment, such as `production`, you don't need this Action: see [Deploy from GitHub Actions](https://docs.rigbox.dev/guides/github-actions).

## Setup

GitHub deployments are on for some accounts only. Link the repository to an existing workspace once, from the project's folder:

```sh
rig login
rig ci link --repo YOUR_ORG/YOUR_REPO --workspace YOUR_WORKSPACE
```

Run the workflow within 24 hours, or link again: the first run in that time claims the link by the repository's name, so check the name first. The workspace comes from the link; the Action never makes one.

The Action deploys the commit of the run, by the `rig.yaml` in the repository. Pass a value for each name under `secrets` there as `env` of the step. A private repository is fetched with the job's own GitHub token.

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  id-token: write
concurrency:
  group: rigbox-production
  cancel-in-progress: false
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          persist-credentials: false
      - uses: rigbox-dev/deploy-action@v1
        id: deploy
```

To have every run the same, pin the Action to a commit and set `cli-version` to a release.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `cli-version` | `latest` | Stable CLI release, with or without `v`; at least v0.20.0. |
| `api-url` | `https://api.rigbox.dev` | Rigbox API base URL, using HTTPS. |
| `audience` | `https://api.rigbox.dev` | Explicit GitHub OIDC audience; must match the server configuration. |
| `working-directory` | `.` | Directory containing `rig.yaml`. |

Linux x64 and macOS Intel/Apple Silicon use the corresponding raw assets from the public [CLI artifact releases](https://github.com/rigbox-dev/cli-artifacts/releases). Linux ARM and Windows aren't supported. The runner needs Bash and Python 3.9 or newer; GitHub-hosted Linux and macOS runners provide them.

The installer checks the stable release version and GitHub's SHA256 asset digest before making the downloaded binary executable. Missing checksums, checksum mismatches, and unexpected download URLs fail closed. macOS binaries receive the same local ad-hoc signing step as the CLI installer.

## Outputs and failures

| Output | Meaning |
| --- | --- |
| `workspace-id` | Workspace from the repository binding. |
| `url` | First app URL reported by the CLI, or an empty string. |
| `apps` | JSON array with app names, slugs, URLs, and tagged outcomes. |
| `success` | `true` only when both the CLI result and exit status succeed. |
| `failures` | Number of failed apps. |
| `duration-ms` | CLI deployment duration in milliseconds. |
| `result` | Full `deploy_finished` JSON event. |
| `exit-code` | Original CLI exit code. |

Partial failures still populate the structured outputs and fail the Action. A failure before the terminal event sets `workspace-id`, `success`, and `exit-code`, but cannot provide a complete deployment result. A malformed result or unexpected workspace also fails. When a CLI error occurs, the Action preserves its nonzero exit code.

Use a follow-up step with `if: always()` to inspect outputs after a failed deployment:

```yaml
      - name: Inspect deployment result
        if: always()
        env:
          DEPLOY_RESULT: ${{ steps.deploy.outputs.result }}
        run: python3 -c 'import os; print(os.environ["DEPLOY_RESULT"])'
```

## Credential handling

The Action requests the configured audience explicitly, posts the GitHub ID token to `/v1/auth/github/token`, and masks the ID token and exchanged credential before running the CLI. The exchanged credential is exported as `RIG_API_KEY` only within the CLI subprocess. For private repositories, `RIG_GIT_PRIVATE=true` and `RIG_GIT_TOKEN` contain the job's ephemeral token; public deployments receive neither variable. OIDC request credentials are removed from the subprocess environment.

Credentials are not placed in command-line arguments, output files, or later-step environment files. JSON endpoint redirects are rejected rather than forwarding credentials. CLI output is streamed with GitHub workflow command interpretation disabled, and output values use distinct delimiters so app text cannot inject additional outputs.

## Development

The Action has no Python package dependencies or vendored JavaScript. Run its offline tests with:

```sh
python3 -m unittest discover -s tests -v
```

Tests cover audience selection, token masking, repository/commit binding, public/private credential separation, release versions and assets, checksum enforcement, redirect rejection, output injection, partial failures, and real subprocess invocation. End-to-end deployment testing requires a linked repository and a live OIDC-capable Rigbox deployment.
