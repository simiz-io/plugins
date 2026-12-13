# Simiz plugins

Official releases of the Simiz e-commerce plugins.

Every zip published here is built by the CI of this repository from the Simiz
source and carries a build attestation signed by GitHub. None is built or
uploaded by hand. [SECURITY.md](SECURITY.md) describes how releases are
produced and how to verify them.

## Download

Releases are listed on the [Releases page](https://github.com/simiz-io/plugins/releases).
Each is named `<plugin>-<version>` and holds two files:

| File | What it is |
| --- | --- |
| `<plugin>-<version>.zip` | The plugin to install |
| `<plugin>-<version>.zip.sha256` | The SHA-256 of that zip |

The release notes carry the same SHA-256, the commit of the Simiz source the
zip was built from, and a link to the build.

Take zips from this page only. The release workflow lists `woocommerce` and
`prestashop`. A platform can be released only once it is `active` in the Simiz
source: until then the build stops and nothing is published. A plugin appears
here once its first release is published.

## Verify before you install

Keep the zip and its `.sha256` file in the same folder. The examples use
`woocommerce-1.0.0`: replace it with the plugin and version you downloaded.

**1. Check the checksum.**

```sh
cat woocommerce-1.0.0.zip.sha256
sha256sum -c woocommerce-1.0.0.zip.sha256
```

The first command prints the SHA-256 recorded when the zip was released: it
must be the hash in the release notes. The second checks the zip you
downloaded against that file and prints `woocommerce-1.0.0.zip: OK` when it
matches. On macOS, `shasum -a 256 -c` replaces `sha256sum -c`.

**2. Check the attestation.** It confirms that the zip with that hash came out
of the `Release` workflow of this repository. You need the GitHub CLI, signed
in to GitHub (`gh auth login`).

```sh
gh attestation verify woocommerce-1.0.0.zip --repo simiz-io/plugins
```

The command reports `Verification succeeded` and the digest of the zip, which
is the SHA-256 you just checked.

If either check fails, do not install the zip and write to
[support@simiz.io](mailto:support@simiz.io).

## Install

Each zip holds one folder, `simiz-<plugin>`. Install it from your store's
admin as you would any plugin zip for that platform.

## Report an issue

Write to [support@simiz.io](mailto:support@simiz.io) with the plugin, its
version and what happened. For a security problem, see
[SECURITY.md](SECURITY.md).

## For maintainers: publish a release

1. Make sure the version stamped in the Simiz source is the one to release:
   the workflow refuses any other. The platform must be `active` in the source
   at that ref, or the build stops.
2. On the [Actions page](https://github.com/simiz-io/plugins/actions/workflows/release.yml),
   run **Release** with the plugin, the version and the source ref: a branch
   such as `main`, a tag or the full SHA of a commit.
3. Leave **dry run** checked for a first pass: the zip, its `.sha256` and
   `SOURCE_COMMIT` land in the workflow artifact, and nothing is attested or
   published.
4. Run it again with **dry run** unchecked to attest the zip and publish the
   Release. A pre-release version such as `1.0.0-rc.1` is published as a
   pre-release, not as the latest one.

A version is published once. To publish again, bump the version in the source.
