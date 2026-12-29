# Releasing the Xen image

A release here is a new image behind a moving tag. It has no version number or git tag. The [release](https://github.com/edera-dev/xen-oci/actions/workflows/release.yaml) workflow rebuilds `ghcr.io/edera-dev/xen:4.22` and `ghcr.io/edera-dev/xen:4.21` from the tips of the `edera/4.22` and `edera/4.21` branches of [edera-dev/xen](https://github.com/edera-dev/xen). It runs every Monday at 00:00 UTC, and anyone can dispatch it from `main`. Each image is signed with cosign and carries an SBOM that records the Xen commit it was built from.

Changes to Xen itself merge into `edera/4.22` in edera-dev/xen. Changes to the build or the Xen config (`configs/X.Y/`) merge into `main` here. The `nightly-*` and `branch-*` images are for testing and are never pinned in Protect.

## How it reaches Edera Protect

Protect pins `xen:4.22` by digest in `images/Dockerfile.hypervisor`, so a new image does nothing until a pin PR merges there. Protect's image digest bot opens that PR (`chore(deps): update images digests (main)`) daily at 00:00 UTC. A Monday build is picked up on Tuesday unless someone dispatches the bot sooner. A Xen digest change is a high-risk change in Protect and ships in the next minor release. One exception is devOS, which pulls `xen:4.22` without a digest and gets a new image as soon as it is built.

## Decisions a person makes

- Whether to dispatch a build now or wait for Monday. Dispatch only from `main`. A run from any other branch still overwrites the real `4.22` tag.
- Whether the Xen changes since the last pinned image are acceptable. `edera/4.22` is rebased between builds, so someone who knows the Xen branch reviews a diff of the two source trees, not GitHub's compare view.
- Whether to backport a pin to a Protect release branch. Only do this for a documented bug. Every build takes the whole tip of `edera/4.22`, so a backport also brings every other change made since that branch was last pinned.
- Whether to start a new Xen line. That needs configs and a matrix entry here, a hand edit of the tag in Protect, and a minor release. Never a patch.

## Common failures

| Symptom | What to do |
| --- | --- |
| Build fails with "olddefconfig dropped or changed these settings" | A config option changed on the Xen branch. Fix `configs/4.22/*.defconfig` here and rebuild. |
| SBOM step fails after the image was pushed | Re-run the failed job. Do not pin an image whose SBOM is missing. |
| `cosign verify` fails for the new digest | The image came from another branch or another workflow. Do not pin it. Rebuild from `main`. |
| The pin PR changed after you approved it | The bot force-pushed a newer digest. Review the new diff again. |
| e2e fails on the pin PR | Do not merge. Post the run in #engineering. A Xen regression is fixed on `edera/4.22` and rebuilt. |

To run a release step by step, ask Claude to use the `release` skill in this repository (`.claude/skills/release/SKILL.md`).
