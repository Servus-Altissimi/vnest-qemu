# QEMU for Virtual Nest

This is QEMU 11.1.4 with four changes, as Virtual Nest (`com.vozeru.vnest`,
by Vozeru) ships it. Virtual Nest runs Android 10 inside an Android app, and
runs that guest's 32-bit ARM programs with this `qemu-arm`, behind a seccomp
shim, on 64-bit phones that cannot run them themselves.

The changes, one commit each on the `vnest` branch:

- `common-user/mmap-min-addr.c`: Android keeps `/proc/sys/vm/mmap_min_addr`
  from apps; assume its 32 KiB then, so the guest can sit at the host's own
  addresses (a guest base of 0).
- `linux-user/signal.c`: the host signal handler leaves `SIGSYS` unblocked,
  as every call the shim traps arrives as one and a blocked one is fatal.
- `linux-user/syscall.c`: with a guest base of 0, binder and ion ioctls pass
  through unchanged (a 32-bit process on an arm64 kernel speaks binder's 64-bit
  ABI), and ashmem's `size_t` ioctls take their 64-bit numbers.
- `linux-user/syscall.c`: ion's allocation and custom ioctls from before
  Linux 4.12, which hold a `size_t` or a `long`, are converted.

## Building

A static PIE for arm64, from an arm64 cross toolchain with static glibc:

```sh
./configure --cross-prefix=aarch64-linux-gnu- --static --disable-system \
    --enable-linux-user --target-list=arm-linux-user --disable-tools \
    --disable-docs --disable-werror --disable-capstone --disable-slirp \
    --disable-plugins --disable-debug-info
ninja -C build qemu-arm
```

Each release of the app names the tag it was built from, `vnest-<qemu
version>-<n>`.

## Licence

QEMU as a whole is released under the GNU General Public License, version 2,
and the changes here under the same terms. See `LICENSE` and `COPYING`.
