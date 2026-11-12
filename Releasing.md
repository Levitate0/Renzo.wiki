# Releasing

A release is a git tag plus a GitHub release page. CI builds and publishes the
container image from the tag; nothing is built or uploaded by hand.

## What CI does

Workflow: [`.github/workflows/docker-publish.yml`](https://github.com/Levitate0/Renzo/blob/main/.github/workflows/docker-publish.yml)
("Publish image").

| Event | Result |
|---|---|
| Push to `main` | Image built for `linux/amd64` and `linux/arm64`, **not pushed**. A broken build fails the commit that broke it |
| Push of a tag `vX.Y.Z` | Image pushed to `ghcr.io/levitate0/renzo` as `:X.Y.Z`, `:X.Y`, `:X` (not for `v0.*`), `:latest` and `:sha-<commit>` |
| Actions > Publish image > Run workflow | Image pushed with `:sha-<commit>` plus an optional extra tag you type (for example `edge` or `rc1`) |

Details:

- It authenticates with the workflow's own `GITHUB_TOKEN` (`packages: write`).
  No personal token or repository secret is involved.
- Both architectures are built (arm64 under QEMU emulation), with the GitHub
  Actions layer cache.
- The image gets OCI labels with the version (`VERSION` build-arg = the tag
  name) and the commit (`REVISION`), an SBOM, and a signed build-provenance
  attestation.
- The image version comes **only** from the tag. `package.json`'s `version`
  field is not used and does not need bumping.

## Cutting a release

1. Make sure `main` is green (the push build passed) and contains everything
   you want to ship.
2. Pick the next version (semver: `vMAJOR.MINOR.PATCH`). Check the latest with
   `git tag --sort=-v:refname | head -1`.
3. Tag and push:

   ```bash
   git tag v1.6.0
   git push origin v1.6.0
   ```

4. Watch the "Publish image" run in the Actions tab.
5. Create the GitHub release page for the same tag with a changelog: what
   changed for users, fixes, and anything an operator must do when upgrading
   (new environment variables, changed defaults, migrations). With the GitHub
   CLI:

   ```bash
   gh release create v1.6.0 --title "v1.6.0" --notes-file notes.md
   ```

   or use the "Draft a new release" button on the Releases page.

6. Verify the image is pullable anonymously, for example from a machine that
   is not logged in to GHCR:

   ```bash
   docker buildx imagetools inspect ghcr.io/levitate0/renzo:1.6.0
   ```

   It should list both `linux/amd64` and `linux/arm64`.

## Notes

- **Pin versions downstream.** `:latest` moves on every release.
- **Provenance** can be checked with
  `gh attestation verify oci://ghcr.io/levitate0/renzo:<version> --repo Levitate0/Renzo`.
- **Upgrade-breaking changes** (for example switching the image to a non-root
  user, which needs `/data` and `/library` re-owned) belong in a release whose
  notes say so plainly.
- **Jellyfin plugin** releases use their own tags (`jellyfin-v<version>`), which
  do not match `v*.*.*` and so do not trigger an image build. The plugin
  repository manifest lives at `public/jellyfin/manifest.json`.
- **A push that fails with 403** usually means the repository's Actions are not
  allowed to write packages: check Settings > Actions > General > Workflow
  permissions. The error reads like a credential problem but is a permission
  setting.
- GHCR keeps every `sha-` tagged version unless they are cleaned up; there is no
  retention workflow yet.
