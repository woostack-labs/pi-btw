# Release guide

Pushing a `v*` tag runs `release.yml`: it checks and packs the tagged commit, waits for approval,
publishes that tarball to npm, then creates the GitHub release. The release page shows the version's
`CHANGELOG.md` section, then GitHub's list of merged pull requests. Never push a tag as a test.

## This package

- **Before the next release, the owner must confirm** that npm's trusted publisher for
  `@howarewoo/pi-btw` (package **Settings → Trusted publishing**) names the repository
  `woostack-labs/pi-btw`, workflow `release.yml` and environment `npm`. The repository has moved, and
  publishing fails while npm names the old one.
- `/btw`, the hub keys, the four read-only tools and the saved `howarewoo.btw.v1` entries are what
  people rely on. Changing any of them can be a breaking release.
- Before raising the minimum Pi version, check sessions, the tool limit, saving and restoring, and
  the hub on it.

## Release

1. Pick the version. Below 1.0, use a patch for compatible fixes and a minor for features or
   breaking changes; from 1.0, use semantic versioning. Prereleases are rejected.
2. On a branch from current `main`, update the version, then list what was merged since the last
   release:

   ```sh
   npm version <version> --no-git-tag-version
   gh api repos/{owner}/{repo}/releases/generate-notes -f tag_name=v<version> \
     -f target_commitish=main -f previous_tag_name=v<previous> --jq .body
   ```

3. Write a `## [<version>]` section in `CHANGELOG.md`, moving in anything under `Unreleased`. Say what
   changed for users, which Pi versions work and any steps to take, including for saved data. Do not
   list commits or pull requests. Leave older sections alone.
4. Run the checks, then merge the pull request once CI passes:

   ```sh
   npm ci --ignore-scripts
   npm run check && npm run release:check && npm run test:package
   ```

5. Tag the merged commit:

   ```sh
   git tag -a v<version> -m "Release v<version>"
   git push origin v<version>
   ```

6. Review the commit and the validation job, then approve the `npm` environment. This approval is
   the only gate: nothing restricts who can push a `v*` tag.
7. Check the version and provenance on npm and the notes on GitHub, then install the package in a
   clean Pi and try it.

Publishing uses npm trusted publishing and refuses stored tokens, so revoke any npm automation
token that still exists. Renaming `release.yml` breaks publishing.

## Recover

Never move a release tag, reuse a version or bypass a failed check.

- **Failed before npm:** fix the setting or outage and rerun the workflow on the same tag. If the
  code or workflow must change, release a new version; a tag always runs its own copy of both.
- **On npm, but no GitHub release:** rerun the failed job, or run **Release** by hand on the same
  tag. It skips npm when the published contents match, and stops when they differ.
- **Artifacts expired (after 7 days):** rerun every job on the same tag.
- **Bad contents:** release a fixed version and deprecate the bad one with
  `npm deprecate <package>@<version> "<reason>"`. Do not unpublish. Tell people which version to
  install meanwhile, and whether saved data needs migration.
