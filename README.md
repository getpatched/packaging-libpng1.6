# GetPatched recipe: libpng1.6

GetPatched maintains target-specific backports for public distribution source packages. This repository contains the recipe, patch metadata, regression inputs, and license notices; it does not replace the distribution package with an unrelated upstream release.

Package CI tests the target distribution and architecture in Linux containers. The containers share the runner kernel. This recipe has no kernel-specific test matrix. [GetPatched support scope](https://github.com/getpatched/platform/blob/main/docs/project-policies.md#support-scope)

[Package manifest](package-manifest.json) · [Patch metadata](patches/metadata.json)

## Candidate target

| Field | Value |
|---|---|
| Target | Ubuntu 20.04 LTS (Focal), amd64 |
| Pinned source | `libpng1.6` `1.6.37-2` |
| Candidate package version | `1.6.37-2+getpatched1` |
| Requested fixes | CVE-2025-65018, CVE-2026-22695, CVE-2026-22801 |
| Access | Free and public immediately after all release checks |
| Release state | Development candidate; no binary is published |

Debian and other Ubuntu targets are intentionally absent until current signed source indexes, vendor advisories, exact-source applicability, and installed-package checks establish a vulnerable target. No Ubuntu Pro or ESM source or binary is used. This repository does not claim support for arm64.

## Recipe layout

`package-manifest.json` indexes target and patch metadata. `targets/ubuntu/focal-amd64.json` pins the complete Ubuntu source package by exact version, URLs, sizes, and SHA-256 values from the signed-index preflight. `patches/metadata.json` records upstream commits, affected source versions, patch hashes, CVEs, and the required baseline and patched regressions. The source copyright file is retained under `LICENSES/`.

## Patch status

The CVE-2025-65018 candidate uses the final upstream rearchitecture (`218612d`), not the superseded preliminary depth-rejection patch. It includes the follow-up `e4f7ad4` correction for CVE-2026-22695 because that follow-up fixes an over-read introduced by the final CVE-65018 implementation. It also restores each accumulated Adam7 output row before reading later passes, addressing the pixel corruption reported in upstream issue #853. CVE-2026-22801 is tracked separately through upstream commit `cf155de`.

### Focal verification hold · 13 December 2026

[Canonical's advisory](https://ubuntu.com/security/CVE-2025-65018) lists the Focal fix for CVE-2025-65018 in `1.6.37-2ubuntu0.1~esm1`. This recipe starts from the earlier public source `1.6.37-2`. The advisory establishes why the fix matters. It cannot verify this backport.

The [upstream advisory](https://github.com/pnggroup/libpng/security/advisories/GHSA-7wv6-48j4-hj3g) includes 1.6.37 in its affected range. [Platform verification](https://github.com/getpatched/platform/actions/runs/49086076388), the [independent retry](https://github.com/getpatched/actions/actions/runs/49097696629/job/151028400058) and the [latest verification-only run](https://github.com/getpatched/platform/actions/runs/49132265879/job/151137968107) all stopped at the original package. On Focal amd64, installed `1.6.37-2` met the CVE-2026-22801 expectation and the clean CVE-2026-22695 baseline. CVE-2025-65018 remains inconclusive. Platform did not test the patched package.

[Package CI on the maintained branch](https://github.com/getpatched/packaging-libpng1.6/actions/runs/49069009427) tested [the same recipe commit](https://github.com/getpatched/packaging-libpng1.6/tree/a53f7908a8ab6c5450b40a0f49d42e5befaf9584). All 32 native tests passed, along with installed smoke and compatibility checks, signed test APT verification and source retrieval. Neither paired scan reported a finding. Those results leave the CVE verification requirement open.

Keep publication blocked. Require independent, reviewed evidence demonstrating the expected difference on the exact installed Focal amd64 packages. Rerun verification with the full set of checks, including the follow-up regression and Adam7 pixel comparison. A source-only result or a successful ordinary package build cannot satisfy this requirement.

## Licensing

GetPatched-authored recipe files, patches, tests, and documentation are MIT-licensed. Upstream libpng and Ubuntu packaging retain their original licenses and notices; the MIT license does not replace those obligations. No sponsor-only access or binary license applies to this package.

## Build and verification

[Package CI](https://github.com/getpatched/packaging-libpng1.6/actions/workflows/package-ci.yml) runs on pushes to `main` and `getpatched/focal` and builds the targets pinned at the pushed branch tip. It runs the configured tests, verifies binary installation through a temporary signed APT repository, and retains build inputs and paired scan evidence. Release verification and publication use the separate Platform workflow.

A clean build must prove the vulnerable installed baseline, patched installed regressions, normal consumers, package-aware scans against a fixed database, signed repository metadata, anonymous binary installation, and source retrieval on a fresh client. The current candidate is not enabled for production publication.
