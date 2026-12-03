<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Tenstorrent USA, Inc.
SPDX-License-Identifier: Apache-2.0
-->

# Agent instructions for `tenstorrent/nixl`

This repository is the Tenstorrent branch of NIXL. Read [contrib/tt/CONTRIBUTING.md](contrib/tt/CONTRIBUTING.md) and [contrib/tt/README.md](contrib/tt/README.md) before changing anything; they hold the rules shared by humans and agents. This file adds agent-only rules.

## Hard rules

1. **Never push to `main`, never force-push, never move or delete a tag.** Work on a `<user>/<label>.<short-description>` branch and open a draft pull request.
2. **Never open pull requests or issues against `ai-dynamo/nixl`** or comment there. Upstreaming is a human decision.
3. **No Tenstorrent-specific code in NIXL.** Bank tables, NOC coordinates and card addresses belong in tt-metal. NIXL sees only a dma-buf, an offset and an address.
4. **Change upstream files only where the dma-buf path needs it,** keep the hunk minimal, and add the file to the list in `contrib/tt/README.md`.
5. **Do not edit `.github/workflows/` files from upstream.**
6. **Run `pre-commit run` before every commit,** and sign off every commit.
7. **Never run `test/python/test_tt_dmabuf.py` on cards that another process uses,** and never reset a card while a server or test holds it.

## Reporting

State what ran, where, and with which tt-kmd, card firmware, network card firmware and driver, and whether the transfer used RDMA. Label anything not verified.
