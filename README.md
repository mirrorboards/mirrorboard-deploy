# mirrorboard-deploy

The shared GitHub Actions workflow that deploys a mirrorboard instance with
[`xx`](https://github.com/mirrorboards-cli/cli-xx). An instance is a Pulumi program in Rust that
declares rooms and their members on Mirrornet. Its repository keeps a short workflow that calls
this one, so a fix of the steps or a new deployment image reaches every instance at once.

Infra's CI identity only proposes changes. Each owner signs their own part at home with
`xx mirrorboard sign <code>`, and nobody has to watch a run.

## Use

`xx mirrorboard github` sets an instance up: it makes the CI identity and its account, seals a slot
of the stack's passphrase for it, sets the two secrets and opens a pull request with this file in
`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  pull_request:
  push:
    branches: [main]
    # A deployment commits the state and its record itself; a push of them alone deploys nothing.
    paths-ignore:
      - ".pulumi/**"
      - ".stacks/**"
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  deploy:
    uses: mirrorboards/mirrorboard-deploy/.github/workflows/deploy.yml@v1
    with:
      identity: ci-<instance>/<instance>-ci
    secrets:
      INFRA_VAULT: ${{ secrets.INFRA_VAULT }}
      INFRA_RECOVERY_CODE: ${{ secrets.INFRA_RECOVERY_CODE }}
```

The secrets are passed by name, because `secrets: inherit` does not reach a workflow of another
organization.

## Inputs and secrets

| Name | Kind | Meaning |
| --- | --- | --- |
| `identity` | input, required | The CI identity, `<VAULT>/<IDENTITY>` |
| `stack` | input | The stack; without it, the only `Pulumi.<stack>.yaml` of the instance |
| `INFRA_VAULT` | secret | The CI identity's vault, the `.xkeys` file |
| `INFRA_RECOVERY_CODE` | secret | The recovery code of that vault |

Without the two secrets a run only compiles the program and warns that it previewed and deployed
nothing.

The CI identity must have no slot in any platform's passphrase: it lives in repository secrets.
Give it its own vault and account, with a slot in the instance's stack only.

## What a run does

- **Pull request:** previews the change and keeps one comment with the signatures it will ask for.
- **Any other event:** deploys. Resources that wait for their owners' signatures end the run green
  with "⏸ waiting for signatures" and a code to sign. After the owners sign, somebody runs the
  workflow again (`gh workflow run deploy.yml`) and the run finishes the deployment.
- One run of a stack at a time; a queued run waits.

Runs take place in the `mirrorboard-deploy` image, pinned by its digest. The image has `xx`, Pulumi,
the Rust language host and the program's dependencies compiled ahead. The instance's program must
take both SDKs by path, as the image lays them out at
`/mirror/mirrorboards-xboards-instances/<repository>`:

```toml
pulumi = { path = "../../vendors/pulumi-labs/pulumi-rust/sdk/rust/pulumi" }
pulumi_mirrorboard = { path = "../../mirrorboards-core/mirrorboards/mirrorboards-mirrorboard-pulumi/sdk/rust" }
```

## Versions

`v1` is a moving tag: it points at the latest release of version 1, and each release moves it, so
a fix reaches every instance that calls `@v1` at once. Each release also has its own tag, such as
`v1.0.1`, which never moves. An instance that wants to stay on one release calls that tag or a
commit's SHA instead. Only the organization's administrators may create, move or delete `v*` tags.

| Release | Deployment image | xx |
| --- | --- | --- |
| `v1.0.3` | `sha256:f840de7c…2250` | 0.5.4: the resources XAutomation, WakePolicy and XJobsAutomation, xmeta descriptions of version 5 |
| `v1.0.2` | `sha256:914b9429…a348` | 0.5.2: names the member who signed for a company, takes a room made in another form, room changes by members with updateRoom |
| `v1.0.1` | `sha256:30fadded…8ebe` | 0.5.1: previews and deploys a stack made but never deployed |
| `v1.0.0` | `sha256:a9e14a3d…7610` | 0.5.0 |
