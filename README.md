# Ghost Docs

This repository contains the official developer documentation for
[Ghost](https://github.com/TryGhost/Ghost), published at
[docs.ghost.org](https://docs.ghost.org/).

## Local development

Local previews require a Node.js version supported by [`package.json`](./package.json).
Node.js 25 and later no longer bundle Corepack, so install it with npm, then
enable pnpm through it and install the repository dependencies:

```sh
npm install -g corepack
corepack enable pnpm
pnpm install
pnpm dev
```

If npm reports `EEXIST`, pnpm or Yarn is already installed globally with npm.
Uninstall only the package the error names, such as `npm uninstall -g pnpm`,
and run the steps again. Corepack then provides that command; if you removed
Yarn and other projects need it, run `corepack enable yarn`.

The preview is available at `http://localhost:3000` by default.

## Validation

Run the documentation checks before opening a pull request:

```sh
pnpm lint
pnpm test
pnpm a11y
```

These checks currently expose known findings on `main`. Compare your results
with `main` and avoid introducing additional failures.

See the [contribution guide](.github/CONTRIBUTING.md) for the repository
workflow.

## Deployment

The Mintlify GitHub App creates pull request previews. Merging to `main`
triggers deployment to [docs.ghost.org](https://docs.ghost.org/); monitor the
`Mintlify Deployment` check for the result.

---

## Copyright & License

Copyright (c) 2013-2026 Ghost Foundation. All rights reserved.

This code is considered closed-source and not for distribution. There is no
open source license associated with this project.
