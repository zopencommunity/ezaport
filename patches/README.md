# ezaport patches

## zos.patch
Applied to the eza 0.23.5 source for z/OS cross-compilation:

1. `Cargo.toml` — adds `[patch.crates-io]` overlay entries (libc, getrandom,
   uzers, terminal_size); makes `plist` optional (macOS-only feature).
2. `src/lib.rs`, `src/main.rs` — `#![feature(let_chains, unsigned_is_multiple_of)]`
   (rustc 1.86 nightly gates for rust-version 1.90 code).
3. `src/output/code.rs` — `is_multiple_of` → `% 8 != 0`.
4. `src/loc/mod.rs`, `src/output/details.rs` — `.par_iter()` → `.iter()`
   (serial; rayon parallel iterator trait bounds fail on z/OS).
5. `src/fs/feature/xattr.rs` — `plist_value_display` stubbed (returns None).

## Overlay dependencies (on LoP, ~/rust_overlays/)

- **uzers-zos** — user/group lookup stubbed for z/OS (the LE `getpwuid_r`
  through the Rust libc fork has a linkage mismatch; eza shows numeric UIDs).
  Also adds `target_os = "zos"` to the `os::unix` cfg list and stubs
  `getgrouplist`.
- **terminal-size-zos** — always returns 80x24 (z/OS terminal ioctl not
  available through the libc fork).

## Build notes

- eza is a standalone Rust **binary** (not a pyo3 extension): cross-compile
  on LoP, collect GOFF objects (rlibs + binary codegen objects + std),
  link as a z/OS executable with clang++.
- The link requires **user_shims.c** (compiled with clang, not clang++):
  bridges the Rust libc fork's `_posix_getpwuid_r`/`_posix_getgrgid_r`
  to the z/OS LE `getpwuid_r`/`getgrgid_r` (with `extern "C"` wrapper to
  prevent C++ name mangling).
- `build.rs` must be in the source tarball (generates env vars used at
  compile time).
