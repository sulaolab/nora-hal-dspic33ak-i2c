# NORA migration — where these sources come from (2026-08-09)

This repository used to be the place the I2C HAL was edited. It is not any more.
Since the NORA migration it is a **published snapshot**: `src/` is filled from
the tree that is actually built and run on hardware, and this file records which
tree, which commit, and how the equality was checked.

For this module the **public API is unchanged apart from the rename** — but the
implementation is not. The refresh brings across the fleet-wide interrupt-access
rework described below.

## The chain

```
dsp-sonora audio board project        the tree that runs on hardware
  main = 91adb63
        |  vendored, byte-for-byte
        v
sulaolab/dspic33ak-hal-starter        MPLAB X project, 11 HAL modules
  refactor/nora-hal = b70982d
        |  published, byte-for-byte
        v
sulaolab/nora-hal-dspic33ak-i2c       this repository
```

Direction matters: it used to run the other way (the starter vendored *from* the
standalone repos). It was reversed because only the board project talks to real
I2C devices on real bus wiring, so it is the only place a fix can be validated
before it is published. A fix made here and not upstream would be a fork.

## What the two commits did

| commit | what |
|---|---|
| `b148137` | **rename only** — 10 files, all detected as R100 (100 % similarity). No byte of content changed, so the rename is reviewable on its own. |
| `9e60f69` | **content refresh** — the 10 files replaced with the starter's bytes, plus a new `src/README.md`. |

### The rename mapping

| before | after | why |
|---|---|---|
| `src/dspic33ak_i2c.h` | `src/nora_i2c.h` | public header: shared types / lifecycle |
| `src/dspic33ak_i2c_master.h` | `src/nora_i2c_master.h` | public header: master API |
| `src/dspic33ak_i2c_slave.h` | `src/nora_i2c_slave.h` | public header: slave API |
| `src/dspic33ak_i2c_master.c` | `src/nora_i2c_dspic33ak_master.c` | backend: tagged |
| `src/dspic33ak_i2c_slave.c` | `src/nora_i2c_dspic33ak_slave.c` | backend: tagged |
| `src/dspic33ak_i2c_common.c` | `src/nora_i2c_dspic33ak_common.c` | backend: tagged |
| `src/dspic33ak_i2c_device.c` | `src/nora_i2c_dspic33ak_device.c` | backend: tagged |
| `src/dspic33ak_i2c_device.h` | `src/nora_i2c_dspic33ak_device.h` | backend-private: tagged |
| `src/dspic33ak_i2c_reg.h` | `src/nora_i2c_dspic33ak_reg.h` | backend-private register layer: tagged |
| `src/dspic33ak_i2c_common.h` | `src/nora_i2c_dspic33ak_internal.h` | **also renamed in substance** — it is not the header of `_common.c`, it is the internal header the whole backend shares, and `_common.h` read as if it were the former |
| *(new)* | `src/README.md` | source-tree guide, carried over from upstream |

The tag is `_dspic33ak`, not `_dspic33a`. `dsPIC33A` is the *core* family name;
these files drive dsPIC33AK I2C SFRs. A dsPIC33CK backend would be `_dspic33ck` —
a different silicon family (dsPIC33**C**), never shortened to `_dspic33c`.

## Proof of identity with the upstream tree

Git blob hashes, this repository at `9e60f69` vs `dspic33ak-hal-starter` at
`b70982d`. Identical hash = identical bytes; git normalises EOLs into the blob on
both sides, so the CRLF working trees do not disturb the comparison.

| file | blob | bytes |
|---|---|---|
| `src/README.md` | `0d0a690ac581` | 2017 |
| `nora_i2c.h` | `e89f79ee8d45` | 2302 |
| `nora_i2c_master.h` | `e5d9a6dd6543` | 5993 |
| `nora_i2c_slave.h` | `bd2f6d778a24` | 2479 |
| `nora_i2c_dspic33ak_master.c` | `286fa959e641` | 45355 |
| `nora_i2c_dspic33ak_slave.c` | `addf126b0c54` | 9759 |
| `nora_i2c_dspic33ak_common.c` | `7c5d212a2dab` | 3799 |
| `nora_i2c_dspic33ak_device.c` | `dd7be2cfb067` | 9527 |
| `nora_i2c_dspic33ak_device.h` | `2c31796df5b4` | 1332 |
| `nora_i2c_dspic33ak_internal.h` | `606220d74a4f` | 1389 |
| `nora_i2c_dspic33ak_reg.h` | `6309283aca5a` | 6623 |

**11 of 11 identical.**

## What actually changed in the content refresh

Method: take each new file, reverse the naming (`nora_` → `dspic33ak_`,
`NORA_` → `DSPIC33AK_`, and strip the `_dspic33ak` backend tag from the file
names), and diff against the pre-rename blob. Whatever is left is *not* naming.

| file | +added | −removed | non-comment | verdict |
|---|---|---|---|---|
| `nora_i2c.h` | 8 | 5 | +0 / −0 | comments only |
| `nora_i2c_master.h` | 5 | 5 | +0 / −0 | comments only |
| `nora_i2c_slave.h` | 6 | 13 | +0 / −0 | comments only |
| `nora_i2c_dspic33ak_master.c` | 3 | 2 | +1 / −1 | real change (one line) |
| `nora_i2c_dspic33ak_slave.c` | 11 | 11 | +11 / −11 | real change |
| `nora_i2c_dspic33ak_common.c` | 1 | 1 | +1 / −1 | real change (one line) |
| `nora_i2c_dspic33ak_device.c` | 213 | 15 | +183 / −15 | real change |
| `nora_i2c_dspic33ak_device.h` | 14 | 0 | +7 / −0 | real change |
| `nora_i2c_dspic33ak_internal.h` | 12 | 17 | +4 / −4 | real change |
| `nora_i2c_dspic33ak_reg.h` | 8 | 33 | +0 / −21 | real change (removal only) |
| `src/README.md` | — | — | — | new file |

**0 of 10 pure rename, 1 new file** — but read the non-comment columns before
reading that number. All three *public headers* are comment-only changes: not one
non-comment line differs in any of them.

### API delta: zero

**41 functions and 23 macros/enumerators, before and after, with the same
signatures.** The whole of the diff above sits below the contract.

### What the delta consists of

One change, in one place, with consequences spread over five files: **CPU
interrupt bits are no longer reached through a table of `IFSx` / `IECx` pointers
plus a mask.** They are written through the DFP bit aliases (`_I2CxIF`, `_I2CxIE`,
`_I2CxIP`, …) in small per-instance accessors in `nora_i2c_dspic33ak_device.c`.

That accounts for the shape of the numbers exactly:

* `_device.c` **+183** — the accessors, one `switch` arm per instance per bit.
* `_device.h` **+7** — their declarations.
* `_reg.h` **−21 with nothing added** — the pointer table it used to hold is gone.
* `_slave.c` **+11 / −11** and one line each in `_master.c` / `_common.c` — call
  sites moving from table lookups to accessor calls.

Two reasons the fleet made this change, both recorded in the comment that replaced
the table in `nora_i2c_dspic33ak_reg.h`:

* `IFSx` / `IECx` are shared by every peripheral in the bank, so a pointer-and-mask
  read-modify-write can undo a bit another interrupt changed in between. Writing a
  DFP alias with a literal value lets the compiler emit one atomic bit operation.
* The old descriptors carried **hard-coded `IFS2` / `IFS3` masks that are only
  valid on AK512** — per-device bank knowledge sitting in code that claimed to be
  device-neutral. A hand-maintained table like that can name the wrong register
  for one instance and silently kill its interrupt, with nothing to catch it at
  build time. That is not hypothetical: it happened in this fleet's UART HAL,
  where UART1's entry pointed at `IFS2` instead of `IFS3` and the symptom was
  "printf works but keys do nothing". The sweep across the other HALs, including
  this one, came out of that bug.

The I2C layer reports an unmapped instance at runtime rather than at build time:
`nora_i2c_device_event_irq_is_mapped()` answers whether the instance's aliases
exist, and the accessors return `false` when they do not. (The UART HAL, where the
bug actually bit, went further and made that case a compile-time `#error`.)

The public-header comment churn is the same story in prose, plus the header
comments now name the new file names.

## Comment corrections made here ahead of upstream — since converged

Everything above describes the state as published on 2026-08-08, when every file under
`src/` was byte-identical to upstream. On **2026-08-09** a documentation review found a
class of error that the identity proof above cannot see, and it was fixed here first
rather than waiting for the next upstream refresh.

**Converged later the same day, so this section is history and not an open delta.**
The corrections below are now in the audio-board tree as well: `dsp-sonora`
`fix/nora-naming-convergence` `1615e04` copied them back byte-for-byte, after
checking that each file's pre-copy blob equalled its pre-fix blob, so the identity
holds by construction rather than by inspection. That branch lands on `main`
together with the rest of the migration, which is why the chain above still names
the pre-convergence `main` commit.

* `src/README.md` — two mentions of the `dsPIC33A` backend, corrected to `dsPIC33AK`.
  The folder README's own description of the `.c` / `.h` pairing was already correct.
* `README.md` (repository root) — the claim that "every `.c` has a paired `.h`" stopped
  being true when the refresh replaced `..._common.h` with `..._internal.h`:
  `..._common.c` now shares that internal header with the master and slave engines.
  This is the one correction in this list that is outside `src/`, so it does not affect
  the byte-identity claim.
* `src/nora_i2c_dspic33ak_device.h`, `..._internal.h`, `..._reg.h` — four comments said
  `dsPIC33A` where they mean the dsPIC33AK backend. The `dsPIC33A/h/` DFP path in
  `..._reg.h` was left alone; it is a literal directory name.

No executable code changed. The edits are comments and Markdown; the compiled
result is unchanged.

What is claimed, precisely, is `Sonora == Starter` for every shared HAL file. It is
deliberately **not** stated as byte identity across the whole fleet:
`dsp-sonora-dual-partition` carries intentionally divergent variants of some
backends and is reconciled separately.

### Why the proof in "Proof of identity" does not catch this

Step 3 reverse-normalises the NORA names back to `dspic33ak_*` and diffs against the
pre-rename blob, so whatever is left is not naming. Two error classes cancel out exactly
in that diff and are therefore invisible to it. Two more slipped past the sweep that was
supposed to back the diff up, for a different reason: the sweep's own shape -- which
extensions it opened, which pattern it matched -- decided what it was able to see.

* **A document reference to a file that was renamed.** A prose mention of
  `nora_<mod>_hw.{c,h}` reverse-normalises to `dspic33ak_<mod>_hw.{c,h}`, which is the
  *correct* pre-rename name — the diff is empty, yet the file is now called
  `nora_<mod>_dspic33ak_hw.{c,h}` and the reference is dead. The same cancellation hides
  `Nora` vs `NORA` and `dsPIC33A` vs `dsPIC33AK`: both sides of the diff are naming, so
  naming errors are exactly what it is blind to.
* **A document that omits a file the refresh added.** An absent line produces no diff
  line at all.
* **A sweep whose file-extension filter is narrower than the tree.** A `.c`/`.h` sweep
  cannot see a defect in a `.h_example` file. The file is present, the pattern matches
  nothing, and the empty result reads as "clean".
* **A grep shape that cannot express the name it is looking for.** `NORA_NVM_[A-Z][a-z]`
  was used to find mixed-case function names and silently cannot match
  `NORA_NVM_CRCPreflight`, because two capitals follow the prefix. The sweep returned a
  strict subset of the real hits and looked complete.

These blind spots were observed across the NORA-HAL migration fleet; the subset that
affected *this* repository is the list above. None of them is detectable by
reverse-normalisation. What does detect them is resolving every `nora_*.{c,h}`
mentioned in prose against the actual contents of `src/`, reading every
`dsPIC33A` / `Nora` hit rather than counting them, and — for the last two — letting
the tree decide which extensions the sweep covers and searching for exact names
rather than for a pattern that merely resembles them. That is how these were found.

## Hardware evidence

There is no build or test in this repository — it is sources only. The evidence is
the upstream project's: `dspic33ak-hal-starter`
`docs/nora_hal_migration_analysis.md` §11e records a PASS run of all 11 NORA-ised
modules on PKOB4 `020085204RYN000057` (dsPIC33AK512MPS512, Device ID `0xa77c`) on
2026-08-09.

Scope, stated plainly: the I2C coverage there is the bus scan — device
enumeration on the board's I2C instances, which exercises master addressing, ACK
handling, and the timeout path. The slave engine and the interrupt accessors are
**not** separately re-validated by that run; the slave path's evidence remains the
I2C2-master ↔ I2C3-slave loopback recorded in the README's Status section. Since
the changed code is the interrupt-access layer, treat §11e as evidence that the
rework did not break the master path, and the earlier loopback as the slave
evidence.

## Consumer impact

* The public namespace changed from `dspic33ak_*` / `DSPIC33AK_*` to `nora_*` /
  `NORA_*` and **no compatibility aliases were added**. Call sites must be
  renamed; the substitution is purely textual.
* The `#include` names changed — see the rename mapping above. Note that
  `dspic33ak_i2c_common.h` did not simply gain a namespace: it is now
  `nora_i2c_dspic33ak_internal.h`.
* Nothing else at the API level. 41 functions, 23 macros, unchanged signatures.
* **`dspic33ak-i2c-cmsis-driver` will not build against this version.** Its
  `tools/sync_hal_from_upstream.py` hardcodes both the upstream repository name
  and the HAL file list, and its wrapper calls `dspic33ak_i2c_*`. Both need
  updating; that work is tracked with the other CMSIS-Driver repositories, not
  here.
