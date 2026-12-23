# Security review: workflows and supply chain

This repository publishes the FastEdge extension to the VS Code Marketplace and attaches the
packaged `.vsix` files to a GitHub release. A defect in `.github/**` can publish an extension
nobody reviewed, to every user who installs it.

Check every change to `.github/**` or the lock file against the classes below.
`workflow-lint.yaml` checks the classes marked *(linted)* on every change to `.github/**`;
the rest need a reader.

- **C1 PR code on trusted runners or near secrets** *(linted)*. This repository is
  public: no job runs on a self-hosted runner. `pull_request_target` or `workflow_run`
  that checks out PR code while secrets are available is a finding.
- **C2 Secrets handed to movable code** *(linted)*. Every action outside this repository
  is pinned to a full commit SHA (Dependabot keeps the pins current), above all one that
  receives a write token or the Marketplace token.
- **C3 Floating tools where secrets or publishing are** *(partly linted)*. The release job
  installs only exact versions: Node and pnpm are pinned in `.github/setup-node`, no
  `curl | sh`, no `dlx` or `@latest`. The lock file is committed and installs are frozen
  (`pnpm --frozen-lockfile`).
- **C4 Untrusted text in scripts** *(linted)*. Tag names, PR titles, branch names,
  workflow inputs and step outputs are never interpolated into a `run:` script with
  `${{ }}`; pass them through `env:`.
- **C5 Poisoned caches** *(partly linted)*. The release job restores no cache.
- **C6 Secrets in the repository.** No credential in committed files or history. The
  Marketplace token lives only in the `marketplace` environment, which deploys from `v*`
  tags and `main`; it reaches `vsce` through `VSCE_PAT`, never a command line. A secret no
  workflow reads is deleted.
- **C7 Over-broad tokens** *(partly linted)*. `permissions:` are the least each workflow
  or job needs, with read-only or none as the default; checkouts set
  `persist-credentials: false`. No workflow uses Vault: secrets come from GitHub environments.
- **C8 Runner and repository settings** *(not lintable)*. Self-hosted runner groups must
  not accept public repositories. Checked in the organisation settings, not in this tree.

Releases run on a pushed `v*` tag, or by hand from `main` with a tag name.
