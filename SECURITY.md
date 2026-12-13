# Security policy

## Report a vulnerability

Write to [support@simiz.io](mailto:support@simiz.io). Please do not open a
public issue for a security problem. Include the plugin, its version and what
you observed. The same address takes a report that a published zip fails one
of the checks below.

## How a release is produced

A release is started by hand: a maintainer with write access runs the
**Release** workflow (`.github/workflows/release.yml`). It has no other
trigger, and nothing reaches the Releases page outside of it.

The workflow has two jobs.

**`build`** runs on a GitHub-hosted machine with read-only access to this
repository.

1. It checks the plugin, the version and the source ref (a branch, a tag or a
   commit), then checks out the private Simiz source at that ref with a
   read-only deploy key, which is removed as soon as the checkout is done.
2. It installs only what the plugin generator needs, from the public npm
   registry, at the versions fixed by the source lockfile, and runs no
   install script.
3. It runs the generator and keeps exactly one archive, whose version must be
   the one asked for.
4. It checks the archive: every entry under one top-level folder and none
   pointing outside it, and every PHP file passing `php -l` in a
   `php:8.2-cli` container with no network.
5. It computes the SHA-256, records the commit of the source, and uploads the
   zip, its `.sha256` and `SOURCE_COMMIT` as a workflow artifact.

**`release`** runs only when the dry run option is unchecked. It downloads
that artifact, checks the zip's SHA-256 against the one `build` computed,
refuses a version that is already published, attests the zip with
`actions/attest-build-provenance`, then creates the GitHub Release with a
token limited to this repository's contents.

A dry run is the default. It attests nothing and publishes nothing: an
attestation is a public record, written only for a zip that is released.

Third-party actions are pinned to a commit.

## How to verify a zip

Both checks are described in the [README](README.md), with the commands.

- **The checksum** tells you that the zip you hold is the one that was
  published.
- **The attestation** tells you that the zip with that hash was produced by
  the `Release` workflow of `simiz-io/plugins`, on a runner hosted by GitHub.
  It is signed by GitHub and recorded in a public transparency log, so it
  cannot be forged here and cannot be removed.

## What this does not cover

- The attestation is about where and how a zip was built. It says nothing
  about whether the plugin is free of bugs.
- Builds are not reproducible byte for byte: file times and the build date
  go into the zip. Building the same source commit twice gives two different
  hashes. The published `.sha256` is the reference.
- The Simiz source is private, so the build cannot be repeated in public.
  `SOURCE_COMMIT` in the workflow artifact and the commit in the release
  notes say which commit was built.
- The zips are not signed with GPG. The attestation is the signature.
