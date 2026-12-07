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

If npm reports `EEXIST`, an existing pnpm or Yarn executable is at the path the
error names. Remove that pnpm or Yarn install (for an npm-installed one, run
`npm uninstall -g pnpm` or `npm uninstall -g yarn`), or move the file away,
then run the steps again. Corepack can provide Yarn for other projects with
`corepack enable yarn`.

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
