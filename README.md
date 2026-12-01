# mirrorboard-deploy

The shared GitHub Actions workflow that deploys a mirrorboard instance. An instance is a Pulumi
program in Rust that declares rooms and their members on Mirrornet. Its repository keeps a short
workflow that calls this one, so a fix of the steps or a new deployment image reaches every
instance at once.

Version 2 runs [`x`](https://github.com/mirrorboards-cli/cli-x) (`x mirrorboard deploy`, X-199 of
docs-x-cli); version 1 runs [`xx`](https://github.com/mirrorboards-cli/cli-xx). Pulumi runs only
here, in GitHub Actions, never on a person's device (X-196).

Infra's CI identity only proposes changes. Each owner signs their own part on their device with
`x deployment sign <code>` (version 1: `xx mirrorboard sign <code>`), and nobody has to watch a
run.

## Use

The CI identity is made first, with its own vault, and its account:

```sh
x vault create ci-<instance> --sync-file ~/credentials/ci-<instance>.xkeys \
  --recovery-code-file ~/credentials/ci-<instance>.recovery
x identity create <instance>-ci --in-vault ci-<instance>
x account create --identity <instance>-ci
```

Then `x mirrorboard ci create`, in the instance's directory, sets the instance up: it seals a slot
of the stack's passphrase for the CI identity, sets the two secrets and opens a pull request with
this file in `.github/workflows/deploy.yml`:

```sh
x mirrorboard ci create <instance>-ci --identity <your identity> --stack prod \
  --ci-vault-file ~/credentials/ci-<instance>.xkeys \
  --ci-recovery-code-file ~/credentials/ci-<instance>.recovery
```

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
    uses: mirrorboards/mirrorboard-deploy/.github/workflows/deploy.yml@v2
    with:
      identity: ci-<instance>/<instance>-ci
      stack: prod
    secrets:
      INFRA_VAULT: ${{ secrets.INFRA_VAULT }}
      INFRA_RECOVERY_CODE: ${{ secrets.INFRA_RECOVERY_CODE }}
```

An instance set up with `xx mirrorboard github` calls `@v1` and keeps working; it moves to `@v2`
by changing that one line.

The secrets are passed by name, because `secrets: inherit` does not reach a workflow of another
organization.

## Inputs and secrets

| Name | Kind | Meaning |
| --- | --- | --- |
| `identity` | input, required | The CI identity, `<VAULT>/<IDENTITY>` |
| `stack` | input | The stack; without it, the only `Pulumi.<stack>.yaml` of the instance |
| `network` | input, version 2 | The network as `x` names it; without it, `x`'s default |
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

Runs take place in a deployment image, pinned by its digest: `mirrorboard-deploy-x` for version 2,
`mirrorboard-deploy` for version 1. The image has `x` (or `xx`), Pulumi, the Rust language host and
the program's dependencies compiled ahead, so a run compiles only the instance's own crate. The instance's program must
take both SDKs by path, as the image lays them out at
`/mirror/mirrorboards-xboards-instances/<repository>`:

```toml
pulumi = { path = "../../vendors/pulumi-labs/pulumi-rust/sdk/rust/pulumi" }
pulumi_mirrorboard = { path = "../../mirrorboards-core/mirrorboards-pulumi/pulumi-mirrorboards/sdk/rust" }
```

## Versions

`v1` is a moving tag: it points at the latest release of version 1, and each release moves it, so
a fix reaches every instance that calls `@v1` at once. Each release also has its own tag, such as
`v1.0.1`, which never moves. An instance that wants to stay on one release calls that tag or a
commit's SHA instead. `v2` moves the same way over the releases of version 2, which runs `x`;
`v1` stays on the releases of `xx`. Only the organization's administrators may create, move or delete `v*` tags.

| Release | Deployment image of x (`mirrorboard-deploy-x`) | x |
| --- | --- | --- |
| `v2.2.0` | `sha256:9ee02c42…d4e34` | cli-x 70a422c with pulumi-mirrorboards 1765ab3: a member leaves a room with its key as it is, and only `RoomMember.rotateKeyOnRemoval` turns the key in the removal's transaction, after the other removals of a signing (TW-12 as amended on 2026-12-01, X-234); `deployment sign --as` for a company that one founder signs for alone (X-227); a room's databases carried over to its new epoch (X-229, X-230) |
| `v2.0.2` | `sha256:ab080ec4…a5acb` | cli-x 9992e30 with pulumi-mirrorboards 99a24f8: the preview of the run proposes every room and member at once, so an owner signs a room and its members in one `x deployment sign` |
| `v2.1.0` | `sha256:72ecf665…20edfcc` | cli-x 84edfc7 with pulumi-mirrorboards 043631d: a member's roster line with access `room`, `RoomMember.xhttp` for a taskforce's server, the room's key turned when a member leaves and every earlier epoch for a new member (taskforce-wdrozenie P-1, P-2, P-4, P-5; X-219 to X-222) |
| `v2.0.1` | `sha256:2b7536bd…79131` | cli-x 82904d4 with pulumi-mirrorboards 0888c69: the provider proposes when x names no signing identity, instead of failing the deploy |
| `v2.0.0` | `sha256:9b7d5c20…75bc9` | cli-x e9215d4: `x mirrorboard deploy`, its CI identity proposes through the session of x's vault |

| Release | Deployment image (`mirrorboard-deploy`) | xx |
| --- | --- | --- |
| `v1.0.3` | `sha256:f840de7c…2250` | 0.5.4: the resources XAutomation, WakePolicy and XJobsAutomation, xmeta descriptions of version 5 |
| `v1.0.2` | `sha256:914b9429…a348` | 0.5.2: names the member who signed for a company, takes a room made in another form, room changes by members with updateRoom |
| `v1.0.1` | `sha256:30fadded…8ebe` | 0.5.1: previews and deploys a stack made but never deployed |
| `v1.0.0` | `sha256:a9e14a3d…7610` | 0.5.0 |
