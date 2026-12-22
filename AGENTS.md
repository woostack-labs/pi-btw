# Contributing

## Run and check

```sh
npm ci --ignore-scripts
pi -ne -e ./index.ts   # try the checkout for one run, without your installed extensions
npm run check          # lint, formatting, types and tests
npm run test:package   # pack, install the tarball elsewhere and load it in Pi
```

- Node runs the TypeScript directly, so there is no build step. `npm run lint:fix` and
  `npm run format` apply fixes. CI runs both checks on Node 22.19 and 24.
- To try the hub without a provider, add `-e ./test/interactive-fixture.ts --model btw-smoke/offline`
  to the `pi` command. It answers with canned text.
- The minimum supported version is Pi 1.5.2, but the tests run only on the newer version pinned in
  `package.json`. Code that looks unused there may still serve the minimum, so check against it
  before deleting.

## Pull requests

- Use a Conventional Commit title, such as `feat(hub): add collapsible output`, with `!` for a
  breaking change. Titles appear in the release notes as written.
- Explain user-facing changes, compatibility and migration in the description.
- Do not edit `CHANGELOG.md`. Only [release](docs/releases.md) pull requests change it.
