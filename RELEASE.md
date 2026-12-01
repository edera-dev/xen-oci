# Releasing the Xen image

This runbook takes a change on Edera's Xen branch to a published image and then into Edera Protect. Work through it in order and tick a step only when its **Verify** line is true.

A release here has no version number or git tag. It is a new digest behind a moving tag. The [release](https://github.com/edera-dev/xen-oci/actions/workflows/release.yaml) workflow rebuilds `ghcr.io/edera-dev/xen:4.22` and `ghcr.io/edera-dev/xen:4.21` from the tips of the `edera/4.22` and `edera/4.21` branches of [edera-dev/xen](https://github.com/edera-dev/xen). It runs every Monday at 00:00 UTC, or when you dispatch it. It signs each image with cosign and attaches a CycloneDX SBOM that records the Xen commit it was built from.

A tag such as `4.22` points at a new image every week. A digest (`sha256:...`) names one exact image and never changes. Protect pins `xen:4.22` by digest in `images/Dockerfile.hypervisor`, so a new image does nothing until a pin PR merges in protect. Protect treats a Xen digest change as high risk ([rule 2](https://github.com/edera-dev/protect/blob/main/RELEASE.md#rules-that-never-bend)).

Tool setup, the glossary and who to ask are in protect's runbook: [Before your first release](https://github.com/edera-dev/protect/blob/main/RELEASE.md#before-your-first-release), [Words you will see](https://github.com/edera-dev/protect/blob/main/RELEASE.md#words-you-will-see) and [Who to ask](https://github.com/edera-dev/protect/blob/main/RELEASE.md#who-to-ask).

## Which image is which

| Tag | Written by | Built from | Signed and SBOM | Pin it in protect |
| --- | --- | --- | --- | --- |
| `4.22`, `4.21` | `release.yaml`, Mondays 00:00 UTC or dispatch | Tip of `edera/4.22`, `edera/4.21` | Both | Yes. Protect pins `4.22` |
| `nightly-edera_X.Y` | `nightly.yml`, daily 00:00 UTC | Tip of every `edera/X.Y` branch | Signed, SBOM step currently fails | No |
| `branch-<ref>` | `branch.yml`, dispatch only | Any ref you name, amd64 only | Neither | Never |
| `nightly`, `4.18.x` to `4.20.x` | No current workflow | Unknown | Unknown | Never |

## Before you start

- [ ] **S1 Do protect's [Before your first release](https://github.com/edera-dev/protect/blob/main/RELEASE.md#before-your-first-release) S1 to S3, then install the registry tools.**

  ```bash
  brew install crane cosign
  gh repo clone edera-dev/xen ~/src/xen
  ```

  Verify: `crane version` and `cosign version` each print a version, and `git -C ~/src/xen remote get-url origin` ends in `edera-dev/xen.git`.

## Checklist R: publish a new image

- [ ] **R1 Confirm your change is on the branch the image is built from.** Changes to Xen itself merge into `edera/4.22` in edera-dev/xen. Changes to the build or the Xen config (`configs/4.22/amd64.defconfig`, `configs/4.22/arm64.defconfig`) merge into `main` here.

  ```bash
  gh api 'repos/edera-dev/xen/commits/edera%2F4.22' --jq '.sha + " " + (.commit.message | split("\n")[0])'
  gh api repos/edera-dev/xen-oci/commits/main --jq '.sha + " " + (.commit.message | split("\n")[0])'
  ```

  Verify: the first line is your Xen commit or a later one, and the second is your build change or a later one. Write the Xen SHA in your tracking notes as `<xen-sha>`.
- [ ] **R2 Start the build, or wait for Monday.** Dispatch only from `main`. A run from any other branch still overwrites the real `4.22` tag, and the next pin PR in protect would pick it up.

  ```bash
  gh workflow run release.yaml --repo edera-dev/xen-oci --ref main
  gh run list --repo edera-dev/xen-oci --workflow release.yaml --limit 1
  ```

  Verify: the newest run is `workflow_dispatch` on `main` and is queued or in progress. Its ID is `<run-id>`. The run rebuilds and retags both `4.21` and `4.22`.
- [ ] **R3 Watch it finish** (about 10 minutes).

  ```bash
  gh run watch <run-id> --repo edera-dev/xen-oci --exit-status
  ```

  Verify: both jobs, `oci build xen-4.21` and `oci build xen-4.22`, are green.
- [ ] **R4 Record the digest.**

  ```bash
  gh run view <run-id> --repo edera-dev/xen-oci --log | grep -m1 'pushing manifest for ghcr.io/edera-dev/xen:4.22@'
  crane digest ghcr.io/edera-dev/xen:4.22
  ```

  Verify: both show the same `sha256:...`. Write it down as `<digest>`. If they differ, a later run has retagged `4.22`. Use that run instead.
- [ ] **R5 Check the signature and the source commit.**

  ```bash
  cosign verify \
    --certificate-identity https://github.com/edera-dev/xen-oci/.github/workflows/release.yaml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    ghcr.io/edera-dev/xen@<digest> > /dev/null
  cosign verify-attestation --type cyclonedx \
    --certificate-identity https://github.com/edera-dev/xen-oci/.github/workflows/release.yaml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    ghcr.io/edera-dev/xen@<digest> 2>/dev/null \
    | jq -r '.payload | @base64d | fromjson | .predicate.components[] | select(.name == "xen") | .purl'
  ```

  Verify: the first command exits 0. The second prints `pkg:github/edera-dev/xen@<xen-sha>` with the SHA from R1. A signature from any other workflow or branch means the image did not come from this checklist. Stop and ask in #engineering.

## Checklist P: pin it on protect `main`

- [ ] **P1 Get the pin PR.** Protect's [Image digest update](https://github.com/edera-dev/protect/actions/workflows/digestabot.yml) workflow runs daily at 00:00 UTC on `main`. It updates every pinned image whose tag moved, recomputes the Nix hashes in `nix/packages/xen.nix`, and opens or force-pushes one PR from the branch `update-digests-main`. The Monday release finishes after Monday's run starts, so the scheduled pickup is Tuesday's run. To get it now:

  ```bash
  gh workflow run digestabot.yml --repo edera-dev/protect --ref main
  gh pr list --repo edera-dev/protect --head update-digests-main --json number,url --jq '.[] | "#\(.number) \(.url)"'
  ```

  Verify: the PR titled `chore(deps): update images digests (main)` exists, `images/Dockerfile.hypervisor` in its diff shows `<digest>`, and `nix/packages/xen.nix` changed in the same PR. Call it `<pr>`.
- [ ] **P2 List what the new image changes.** `edera/4.22` is rebased between builds, so GitHub's compare view mixes old and new commits. Diff the two source trees instead.

  ```bash
  gh pr diff <pr> --repo edera-dev/protect | grep 'edera-dev/xen:4.22@'
  ```

  The `-` line is the old digest. Run the second command of R5 on it to get `<old-xen-sha>`. Then:

  ```bash
  git -C ~/src/xen fetch origin <old-xen-sha> <xen-sha>
  git -C ~/src/xen diff --stat <old-xen-sha> <xen-sha>
  git -C ~/src/xen log --oneline --no-merges --cherry-pick --right-only <old-xen-sha>...<xen-sha>
  ```

  Verify: you have posted on the PR the file summary and the list of new commits (the last command), and someone who knows the Xen branch has read it.
- [ ] **P3 Review the rest of the PR.** It carries every pin that moved, often the kernel and KVM images too, and each is reviewed with its own runbook. The bot force-pushes the branch every day until it merges, so recheck the diff right before you approve.

  Verify: every changed pin in the diff has been checked by its owner, and nothing changed since your review.
- [ ] **P4 Merge through the merge queue and confirm e2e ran.** On a PR into `main` the e2e jobs show as skipped. They run in the merge queue instead.

  ```bash
  gh run list --repo edera-dev/protect --workflow check.yml --event merge_group --limit 30 \
    --json databaseId,headBranch,conclusion --jq '.[] | select(.headBranch | test("pr-<pr>-")) | "\(.databaseId) \(.conclusion)"'
  gh run view <queue-run-id> --repo edera-dev/protect --json jobs \
    --jq '.jobs[] | select(.name | startswith("e2e")) | "\(.name) \(.conclusion)"'
  ```

  Verify: every e2e job printed is `success`, and `git -C ~/src/protect show origin/main:images/Dockerfile.hypervisor` (after `git -C ~/src/protect fetch origin`) shows `<digest>`.
- [ ] **P5 Hand over to the next protect release.** The pin ships in the next minor. That release's step [A3](https://github.com/edera-dev/protect/blob/main/RELEASE.md#checklist-a-minor-release) lists it as a high-risk change.

  Verify: the P2 summary is linked from the PR so the release manager can find it.

## Checklist B: pin it on a release branch

Do this only to fix a documented bug on `release/X.Y` ([rule 3](https://github.com/edera-dev/protect/blob/main/RELEASE.md#rules-that-never-bend)). Read protect's [B1](https://github.com/edera-dev/protect/blob/main/RELEASE.md#checklist-b-patch-release) and [C2](https://github.com/edera-dev/protect/blob/main/RELEASE.md#checklist-c-expedited-and-customer-specific-releases) first. C2 asks for only the fix in a patch. This repository always builds the whole tip of `edera/4.22`, so a new digest also brings every other change made on that branch since `release/X.Y` was last pinned. You must list those changes (P2) and get them approved.

- [ ] **B1 Get a pin PR that touches only Xen.** If a merged PR on `main` changed only `images/Dockerfile.hypervisor` and `nix/packages/xen.nix`, comment `cherry-pick to release/X.Y` on it and skip to B2. Otherwise let the bot compute the hashes on the release branch and copy only the Xen files:

  ```bash
  gh workflow run digestabot.yml --repo edera-dev/protect --ref release/X.Y
  # wait about 3 minutes for the update-digests-release/X.Y branch, then:
  cd ~/src/protect && git fetch origin
  git switch -c xen-pin-X.Y origin/release/X.Y
  git checkout origin/update-digests-release/X.Y -- images/Dockerfile.hypervisor nix/packages/xen.nix
  git commit -s -m "[X.Y] chore(deps): bump xen image digest"
  git push origin HEAD
  gh pr create --repo edera-dev/protect --base release/X.Y --head xen-pin-X.Y \
    --title "[X.Y] chore(deps): bump xen image digest" --body "<bug link, the P2 summary for this branch>"
  ```

  Close the bot's `update-digests-release/X.Y` PR without merging it. Verify: your PR changes exactly those two files, and `images/Dockerfile.hypervisor` shows the digest you checked in R4 and R5.
- [ ] **B2 Wait for e2e on the PR itself.** Release branches have no merge queue, so the e2e jobs run on the PR.

  ```bash
  gh pr checks <pr> --repo edera-dev/protect | grep -i e2e
  ```

  Verify: every e2e line passes, and the soak protect's B1 requires for active Sev1 POVs has passed and is recorded.
- [ ] **B3 Merge, then follow protect's [Checklist B](https://github.com/edera-dev/protect/blob/main/RELEASE.md#checklist-b-patch-release).** Anything merged into `release/X.Y` ships in the Tuesday patch.

  Verify: the patch tracking issue lists this PR and links the P2 summary.

## Starting a new Xen line

`release.yaml` builds only the versions in its matrix (`4.21`, `4.22`), and the build fails for a version without `configs/X.Y/amd64.defconfig` and `configs/X.Y/arm64.defconfig`. To publish `xen:X.Y`, add both config files and the version to the matrix in one PR here, then do Checklist R for `X.Y`.

Protect's bot only moves digests, never tags. To switch protect to the new line, edit the tag and digest in `images/Dockerfile.hypervisor` by hand, then recompute the Nix values on a Linux machine with `nix` and `crane` installed (the scripts use GNU `sed` and `mktemp`):

```bash
hack/ci/oci-tar-update-nar-hashes.sh ghcr.io/edera-dev/xen images/Dockerfile.hypervisor nix/packages/xen.nix hashes
hack/ci/oci-tar-update-version.sh ghcr.io/edera-dev/xen images/Dockerfile.hypervisor \
  nix/packages/xen.nix boot/xen.config 's/^# Xen\/[a-z0-9]* \(.*\) Configuration$/\1/p'
```

A new Xen version is a high-risk change that belongs in a minor release, never a patch.

## If a step fails

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| `release.yaml` fails at the Xen config step with "olddefconfig dropped or changed these settings" | A config option no longer exists on the Xen branch, or its dependencies are not met | Fix `configs/4.22/*.defconfig` in a PR here, then run R2 again. |
| `release.yaml` fails with "no Xen config for X.Y" | The version has no `configs/X.Y/` directory | Add the configs ([Starting a new Xen line](#starting-a-new-xen-line)). |
| The SBOM step fails after the image was pushed | The image and signature are published, but the SBOM is not attached | Re-run the failed job: `gh run rerun <run-id> --failed --repo edera-dev/xen-oci`. Do not pin a digest that R5 cannot read a Xen SHA from. |
| `crane digest` and the run log disagree in R4 | Another run retagged `4.22` after yours | Use the newest successful run's digest and redo R5. |
| `cosign verify` fails in R5 | The image was pushed by a run from another branch, or by `branch.yml` or `nightly.yml` | Do not pin it. Dispatch R2 from `main` and start again. |
| No pin PR appears after the bot runs | The tag did not move, or the bot failed | Check `crane digest` against `images/Dockerfile.hypervisor` on protect `main`, and the bot's run: `gh run list --repo edera-dev/protect --workflow digestabot.yml --limit 3`. |
| The pin PR's diff changed after you approved | The bot force-pushed a newer digest | Redo P2 and P3 for the new digest. |
| e2e fails in the merge queue or on the release-branch PR | The new Xen breaks Protect, or a flaky rig | Do not merge. Post the run link in #engineering. A Xen regression is fixed on `edera/4.22` and goes through this runbook again. |
| `nightly.yml` is red | The SBOM step uses an empty image name (`sbom-scan-:latest`), and `edera/4.20` has no configs | Nothing in protect uses nightly images. Fix it in a PR here; it does not block a release. |

## Reference

| Workflow | Started by | What it does | Typical time |
| --- | --- | --- | --- |
| [release](https://github.com/edera-dev/xen-oci/actions/workflows/release.yaml) | Mondays 00:00 UTC, or dispatch | Builds `xen:4.21` and `xen:4.22` for amd64 and arm64, signs them, attests an SBOM with the Xen commit | 8 to 13 min |
| [nightly](https://github.com/edera-dev/xen-oci/actions/workflows/nightly.yml) | Daily 00:00 UTC, or dispatch | Builds `nightly-edera_X.Y` for every `edera/X.Y` branch, signs, attests an SBOM | Failing every night at the SBOM step |
| [branch build](https://github.com/edera-dev/xen-oci/actions/workflows/branch.yml) | Dispatch with `xen_ref` | Builds an unsigned amd64 `branch-<ref>` image for testing a Xen branch | 2 to 3 min |
| [test](https://github.com/edera-dev/xen-oci/actions/workflows/test.yml) | PRs and pushes to `main` | Builds both architectures without publishing | 5 to 13 min |
| [Image digest update](https://github.com/edera-dev/protect/actions/workflows/digestabot.yml) (protect) | Daily 00:00 UTC on `main`, or dispatch on any branch | Opens the `chore(deps): update images digests (<branch>)` PR with new digests and Nix hashes | 1 to 3 min |
| [Cherry-Pick PR](https://github.com/edera-dev/protect/actions/workflows/cherrypick.yml) (protect) | Comment `cherry-pick to release/X.Y` on a merged PR | Opens a backport PR | Minutes |

Where things live:

- Xen source: [edera-dev/xen](https://github.com/edera-dev/xen), branches `edera/4.21` and `edera/4.22`
- Xen build config: `configs/X.Y/{amd64,arm64}.defconfig` in this repository
- Protect pin: `images/Dockerfile.hypervisor`, with the matching Nix hashes in `nix/packages/xen.nix`. Nix reads the pin through `nix/fromImages.nix`
- Protect devOS images pull `ghcr.io/edera-dev/xen:4.22` without a digest (`hack/devos/base/images`), so a new image reaches newly built devOS machines before any pin PR merges
