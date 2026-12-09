<!--
SPDX-FileCopyrightText: 2026 Tenstorrent USA, Inc.
SPDX-License-Identifier: Apache-2.0
-->

# Contributing to the Tenstorrent fork of NIXL

This repository is [NIXL](https://github.com/ai-dynamo/nixl) at an upstream release, plus the changes that let an RDMA (remote direct memory access) network card transfer Tenstorrent card memory through a dma-buf. These rules add to the upstream [CONTRIBUTING.md](../../CONTRIBUTING.md); where they differ, these rules win for this repository.

## Issues, reviews and conduct

- Report bugs and request features with [GitHub Issues](https://github.com/tenstorrent/nixl/issues). Include the NIXL and UCX versions, tt-kmd and card firmware versions, the network card and its driver, and the steps to reproduce.
- Submit bug fixes and new functionality as pull requests. Maintainers review pull requests weekly.
- Do not report security vulnerabilities in public issues. Follow [SECURITY.md](../../SECURITY.md).
- All contributors must follow the [Code of Conduct](../../CODE_OF_CONDUCT.md).

## What belongs here

| Belongs here | Does not belong here |
|---|---|
| Generic dma-buf support in the UCX backend: memory that a network card reaches through a dma-buf, of any device | Tenstorrent-specific knowledge in NIXL: bank tables, NOC (network-on-chip) coordinates, card addresses. tt-metal (`ttnn._ttnn.operations.experimental.DramBankDmabuf`) owns them |
| The UCX patch in `contrib/tt/ucx-patches/`, against one released UCX version | A fork of UCX, or UCX source files copied into this repository |
| The wheel build in `contrib/tt/build-tt-wheel.sh` and its packaging | vLLM changes. Those go to [vllm-tt-plugin](https://github.com/tenstorrent/vllm-tt-plugin) |
| Tests of the dma-buf path: `test/gtest/ucx_dmabuf_test.cpp`, `test/python/test_tt_dmabuf.py` | Changes to upstream behavior that a dma-buf does not need |

Keep every change small enough to carry onto the next upstream release. Put Tenstorrent-only files under `contrib/tt/`. When a change must touch an upstream file, keep the hunk minimal and list the file in [Upstream files this fork changes](README.md#upstream-files-this-fork-changes) and in the list of changed files in [NOTICE](../../NOTICE).

This fork must keep exchanging transfers with an unmodified NIXL of the same version: a peer without the Tenstorrent build sees ordinary memory.

## Branches and tags

| Name | What it is |
|---|---|
| `main` | The default branch: an upstream release plus the Tenstorrent changes. Users and vllm-tt-plugin build from a tag on it |
| `vX.Y.Z` | Upstream release tags, as fetched from ai-dynamo/nixl |
| `vX.Y.Z-tt.N` | Tenstorrent releases: upstream `vX.Y.Z` with the Tenstorrent changes, release `N`. A tag is never moved or deleted |
| `<user>/<label>.<short-description>` | Work branches, with dashes, for example `jdoe/fix.self-test-api` |

## Pull requests

- Every change to `main` goes through a pull request with one approving review. Direct pushes and force pushes to `main` are blocked.
- Title each pull request with one label: `[bug]`, `[feat]`, `[build]`, `[test]`, `[doc]`, `[ci]` or `[upstream]`.
- Keep a pull request in draft until its validation is done and recorded in the description.
- Squash-merge ordinary pull requests. The repository allows only squash merges. An `[upstream]` pull request, which merges a new upstream release tag into `main`, is the only exception: it uses a merge commit (see [Moving to a new upstream release](#moving-to-a-new-upstream-release)).
- Sign off every commit (upstream requires the [DCO](https://developercertificate.org)): `Signed-off-by: Your Name <your.email@example.com>`. With AI assistance, add an accurate `Co-Authored-By:` trailer for the assistant and state the assistance in the pull request. The human submitter reviews every changed line and can defend it.
- Run `pre-commit run` before each commit. The hooks come from upstream's `.pre-commit-config.yaml`.

## Validation

Record in the pull request what ran, on which host, and what it did not cover.

| Change | Minimum validation |
|---|---|
| Any code change | NIXL builds (`contrib/tt/build-tt-wheel.sh`), and the `UcxDmabuf*` tests in the `gtest` binary pass (no card needed) |
| UCX backend, UCX patch, wheel | Also `test/python/test_tt_dmabuf.py` on two Blackhole cards. State tt-kmd and card firmware versions, the network card, its firmware and driver, and that the transfer used RDMA |
| Behavior that vLLM sees | Also a prefill/decode (P/D) disaggregation run with vllm-tt-plugin, with the outputs compared to a single server |

`test_tt_dmabuf.py` overwrites a scratch range of DRAM bank 0 on cards 0 and 1. Run it only when nothing else uses those cards.

## Moving to a new upstream release

1. Fetch the upstream tag into this repository.
2. Open an `[upstream]` pull request that merges the tag into `main`; resolve conflicts in the files listed in [Upstream files this fork changes](README.md#upstream-files-this-fork-changes).
3. If NIXL's UCX version changes, port `contrib/tt/ucx-patches/` to it in the same pull request and say so.
4. Validate as for a UCX backend change.
5. Ask a repository admin to merge the pull request with a merge commit:
   1. The admin turns on **Allow merge commits** in the repository settings (**Settings > General > Pull Requests**). If the `default-main-ruleset` ruleset limits the allowed merge methods to squash, the admin also adds **Merge** there.
   2. The admin merges the pull request with **Create a merge commit**.
   3. The admin turns off **Allow merge commits** again, and removes **Merge** from `default-main-ruleset` if it was added.
6. Tag the merge commit `vX.Y.Z-tt.1`.

A merge commit is necessary because it makes the upstream tag an ancestor of `main`. If the pull request is squashed, `main` does not contain the upstream commits, and git uses the earlier upstream release as the merge base for the next upstream merge. Git then applies all upstream changes since that earlier release again, and every upstream hunk that changed again can conflict.

## Upstream workflows

The workflows under `.github/workflows/` come from upstream. Several need NVIDIA runners or secrets (`build_validation.yml`, `blossom-ci.yml`, `aws_efa_validation.yml`, `external_contributor.yaml`); they are disabled in this repository's Actions settings, not deleted, so that upstream merges stay clean. Do not edit upstream workflow files; add Tenstorrent workflows under new names.
