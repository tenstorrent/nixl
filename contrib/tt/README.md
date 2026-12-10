<!--
SPDX-FileCopyrightText: 2026 Tenstorrent USA, Inc.
SPDX-License-Identifier: Apache-2.0
-->

# NIXL for Tenstorrent cards

This fork lets the UCX (Unified Communication X) backend transfer data directly to and from the memory
on a Tenstorrent Blackhole card: an RDMA (remote direct memory access) network card reads and writes the
card's memory, and the data never passes through host memory. It is NIXL 1.5.0
plus a small change to the UCX plugin and a patch to UCX itself. It exchanges
transfers with an unmodified NIXL 1.5.0.

## How card memory is described

The card's driver (tt-kmd 2.10.0 or newer) exports card memory as a dma-buf, a
file descriptor that a network card can register. NIXL identifies memory by an
address, and card memory has none, so the caller also reserves an address range
as large as the dma-buf, with no access rights, to name it. tt-metal does both:
`ttnn._ttnn.operations.experimental.DramBankDmabuf(mesh_device, device_id, bank_id)`
exports one DRAM bank of a card in an open mesh device and has the properties
`fd`, `address` and `size`. Its `close()`, or the end of a `with` block, closes
`fd` and releases the address range. ttnn keeps the class private, under
`ttnn._ttnn`, while its API may still change.

Create the UCX backend with the parameter `dmabuf_memory=true`, and register
memory as `VRAM_SEG` (`"VRAM"` in Python) with a note that says where it lies
in the dma-buf:

```python
agent.create_backend("UCX", {"dmabuf_memory": "true"})
note = f"dmabuf_fd={fd},offset={offset}"
descs = agent.get_reg_descs([(address + offset, length, 0, note)], "VRAM")
agent.register_memory(descs)
```

From then on `address + offset` is used like any other registered address, by
this agent and by remote agents, in transfer lists of type `VRAM`. Deregister
the memory before you close the `DramBankDmabuf` object.

The CPU cannot read or write this memory: touching the address range stops the
process. `dmabuf_memory=true` therefore sets `UCX_TLS=rc`,
`UCX_ZCOPY_THRESH=0` and `UCX_RC_TX_INLINE_RESP=0`, so that UCX only uses RDMA
transports and, for every size, only transfers the network card does by
itself. There is no TCP fallback. Without the parameter, or with a memory type
other than `VRAM_SEG`, a note with `dmabuf_fd=` is refused. A `UCX_*`
environment variable or the backend's `engine_config` parameter that changes
one of these three settings can bring the CPU copies back.

## Build

    contrib/tt/build-tt-wheel.sh

This downloads UCX 1.23.0, applies `contrib/tt/ucx-patches`, builds it, builds
NIXL against it, and writes two Python packages to `dist/`:

- `nixl_tt`: NIXL with the patched UCX inside it.
- `nixl`: a small package that makes `import nixl` load `nixl_tt`.

Set `PYTHON` to the Python version to build for, for example `PYTHON=3.12`, and `MAKE_JOBS` to limit the parallel jobs of the UCX build on a shared host. The script builds NIXL's bundled Abseil even when the system has an older one (Ubuntu 22.04's `libabsl-dev` stops NIXL's meson build otherwise). Install both packages into the environment that runs vLLM:

    pip install dist/nixl_tt-*.whl dist/nixl-*.whl

`nixl_tt` declares `numpy` but not `torch`: NIXL's Python API uses torch only when it is installed, and installing a torch from the package index would replace the environment's CPU torch with a CUDA build, after which `import nixl` looks for a CUDA build of NIXL.

The RDMA libraries (`libibverbs` and the network card's provider) are not in
the package; the machine's own are used.

`nixl_tt` carries the UCX license as `licenses/UCX-LICENSE`, because it
contains UCX libraries, and `ATTRIBUTIONS-CPP.md`, which holds the licenses
of the other C++ libraries it contains. It names Tenstorrent as its author. Its license
field is `Apache-2.0 AND BSD-3-Clause AND MIT`.

## Run

Pick the network card with UCX's usual variable, for example:

    UCX_NET_DEVICES=bnxt_re0:1

## Test

- Anywhere: the `UcxDmabuf*` tests in the `gtest` binary of a NIXL build tree.
- On two Blackhole cards, from the installed packages and a tt-metal that has
  `DramBankDmabuf`: `pytest test/python/test_tt_dmabuf.py`. It
  overwrites part of DRAM bank 0 on cards 0 and 1, so nothing else may be
  using them.

## Limits

- A NIXL built against a UCX without the patch refuses a `dmabuf_fd=` note.
- The patch is for UCX 1.23.0. Another UCX version needs it checked again.
- Tested with both agents on one machine. Transfers between two machines have
  not been tried.
- `import nixl` picks `nixl_tt` ahead of other NIXL builds installed in the
  same environment, except when a CUDA build of PyTorch is installed there.

## Upstream files this fork changes

Tenstorrent-only files live under `contrib/tt/`, plus the new `src/plugins/ucx/dmabuf.cpp`, `src/plugins/ucx/dmabuf.h`, `test/gtest/ucx_dmabuf_test.cpp` and `test/python/test_tt_dmabuf.py`. These upstream files carry Tenstorrent hunks; check them first when merging a new upstream release:

| File | Hunk |
|---|---|
| `meson.build` | Defines `HAVE_UCS_TT_DMABUF` when UCX has the patch |
| `src/plugins/ucx/ucx_backend.cpp`, `ucx_backend.h` | The `dmabuf_memory` backend parameter, and registration of memory with a `dmabuf_fd=` note |
| `src/plugins/ucx/ucx_utils.cpp`, `ucx_utils.h` | `memReg` takes `dmabuf_backed`: a `VRAM_SEG` range backed by a dma-buf skips the GPU memory-type check |
| `src/plugins/ucx/meson.build`, `test/gtest/meson.build` | The new source and test files |
| `test/unit/plugins/ucx/ucx_worker_test.cpp` | Follows the changed registration signature |
| `src/bindings/python/nixl-meta/nixl/__init__.py` | `import nixl` tries `nixl_tt` first |
| `.gitignore` | The build folders of `build-tt-wheel.sh` |
| `README.md` | The Tenstorrent sections at the top |
| `CONTRIBUTING.md` | A pointer to the Tenstorrent contribution rules |
| `SECURITY.md` | The Tenstorrent security policy |

`NOTICE`, `LICENSE_understanding.txt`, `AGENTS.md`, `CLAUDE.md` and `.github/CODEOWNERS` are new files that upstream does not have. Keep the list of changed files in `NOTICE` the same as this table.
