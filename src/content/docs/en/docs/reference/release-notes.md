---
title: "Release notes"
description: "What {{name}} adds to MINIX 3, from the fork to the first release."
sidebar:
  order: 4
---

## Unreleased

:::note
{{name}} has not had a release yet. These notes describe the `{{branch}}`
branch as of December 2026 (up to [PR #542]({{repo}}/pull/542)) and will
become the notes of the first release.
:::

### Summary

{{name}} is a fork of MINIX 3 that runs on 64-bit x86. The last upstream
MINIX code dates from 2018 and ran on 32-bit x86 and ARM. The fork ported the
kernel to amd64, then added multiprocessor support, a reworked virtual memory
system, new and extended file systems, NVMe and USB storage, a newer network
stack with a packet filter, a large part of POSIX's real-time and threads
interfaces, security hardening (position-independent programs at random
addresses, W^X) and a current toolchain (LLVM/clang {{llvm}}). The microkernel
design is unchanged: drivers and servers still run as isolated user
processes, and a crashed driver is still restarted.

Items marked *experimental* work but are opt-in, incomplete, or not covered
by the automated tests.

### Platform and boot

- The amd64 kernel boots to a login prompt (May 2026, on `master`).
- One hybrid ISO boots on both BIOS and UEFI firmware. Under UEFI it uses
  GRUB, Multiboot2 and the GOP framebuffer as text console. See the
  [UEFI boot design](/en/docs/design/uefi-boot/). The image build was fixed
  for GRUB 2.16, which had silently made the ISO BIOS-only
  ([#483]({{repo}}/pull/483)).
- AHCI or IDE is detected at boot. The BIOS boot loader reads MFS version 4
  ([#280]({{repo}}/pull/280)). Hard-disk images boot with the APIC by
  default ([#286]({{repo}}/pull/286)).
- MSI-X interrupts ([#186]({{repo}}/pull/186)), RDRAND entropy at boot
  ([#240]({{repo}}/pull/240)), robust timer calibration
  ([#362]({{repo}}/pull/362)), boot on PCID-capable hypervisors
  ([#363]({{repo}}/pull/363)), the real-time clock under UEFI ([#354]({{repo}}/pull/354)), and boot with more than 4 GB
  of RAM ([#484]({{repo}}/pull/484)).
- The CPU must support `FSGSBASE`. NX, SMEP, SMAP and PCID are used when
  present.
- `setup` finds the installation sets on the amd64 ISO and stops if a set
  fails to extract ([#489]({{repo}}/pull/489)).
- `setup` installs a bootable system on amd64: the MBR and BIOS boot code
  are built for amd64, and VM no longer leaks a page each time it faults in
  a page that is already present ([#497]({{repo}}/pull/497)).
- The ACPI service reads PCI interrupt routing tables of any size, so AHCI no
  longer loses interrupts on QEMU's `q35` machine ([#496]({{repo}}/pull/496)).
- The system is named {{name}} 0.1.0 in the boot menus, the kernel banner,
  the installer, `/etc/motd` and `uname -v`, and has an `/etc/os-release`;
  `uname -s` and `uname -r` stay `Minix` and `3.4.0`
  ([#494]({{repo}}/pull/494)).
- The live CD keeps its writable directories on tmpfs instead of ramdisks, so
  it boots in less memory ([#507]({{repo}}/pull/507)). The single-user entries of the boot
  menus boot single user ([#506]({{repo}}/pull/506)).
- `hw.ncpu` reports the number of CPUs in the machine, not the most the
  kernel supports ([#513]({{repo}}/pull/513)).
- Boots and installs under VirtualBox (tested with 7.2, SATA or IDE, 1 or 2
  CPUs). The fixes behind it also apply elsewhere: an interrupt storm on
  edge-triggered IO APIC lines, secondary CPUs that never set up an xAPIC
  (they hung QEMU with `-cpu host,-x2apic -smp 2`), and IDE DMA descriptors
  that had the wrong size on amd64 ([#526]({{repo}}/pull/526)).
- `setup` installs onto virtio-blk and NVMe disks, and writes the names the
  disk will have once it boots into `fstab` and `boot.cfg`
  ([#522]({{repo}}/pull/522)).
- With the console on a serial line (`console=tty00`), `init` runs one login
  on that line instead of two that fought over it
  ([#523]({{repo}}/pull/523)).

### Multiprocessor (SMP)

- Secondary CPUs come up with their own descriptor tables, under a big kernel
  lock ([#157]({{repo}}/pull/157)). Up to {{maxCpus}} CPUs at compile time;
  tested with 1, 2, 4 and 8.
- A fast path for request–reply messages, and placement of servers that talk
  a lot on the same CPU ([#157]({{repo}}/pull/157)).
- Many SMP fixes: per-CPU timers and page-fault handling, run-queue locking
  ([#283]({{repo}}/pull/283), [#287]({{repo}}/pull/287)–[#289]({{repo}}/pull/289)),
  preemption of CPU-bound threads ([#379]({{repo}}/pull/379)), TLB shootdown
  for multithreaded processes ([#409]({{repo}}/pull/409)).
- Fixes from a POSIX and SMP audit: a migrating process keeps its FPU state,
  page tables are reloaded where they must be, the FPU state is switched in
  under the kernel lock ([#529]({{repo}}/pull/529),
  [#532]({{repo}}/pull/532)). The kernel spinlock spins on a read before it
  tries to take the lock, with no long back-off ([#533]({{repo}}/pull/533)).
- CPU affinity ([#473]({{repo}}/pull/473)) and real-time scheduling,
  `SCHED_FIFO` and `SCHED_RR` ([#464]({{repo}}/pull/464)).
- Design notes: [SMP](/en/docs/design/smp/).

### Memory

- 47-bit user address space: programs can use up to 128 TB of virtual memory
  ([#449]({{repo}}/pull/449), [#450]({{repo}}/pull/450),
  [#452]({{repo}}/pull/452)).
- Clean-page reclaim ([#290]({{repo}}/pull/290)–[#293]({{repo}}/pull/293))
  and compressed anonymous memory with LZ4
  ([#294]({{repo}}/pull/294)–[#298]({{repo}}/pull/298)). See the
  [reclaim design](/en/docs/design/reclaim/).
- Out-of-memory killer and `RLIMIT_AS`/`RLIMIT_DATA`
  ([#311]({{repo}}/pull/311), [#320]({{repo}}/pull/320)).
- `mprotect`, NX for non-executable mappings
  ([#365]({{repo}}/pull/365)–[#367]({{repo}}/pull/367)), writable shared file
  mappings and `msync` ([#410]({{repo}}/pull/410)), shared anonymous memory
  across `fork` ([#487]({{repo}}/pull/487)).
- At most 65530 mappings per user process, and a `MAP_FIXED` `mmap` that
  does not fit fails with `ENOMEM` instead of unmapping
  ([#490]({{repo}}/pull/490)).
- `mlock` and `mlockall` pin pages, and `RLIMIT_MEMLOCK` is enforced
  ([#492]({{repo}}/pull/492)).
- *Experimental:* disk swap in the kernel and VM
  ([#299]({{repo}}/pull/299), [#300]({{repo}}/pull/300),
  [#310]({{repo}}/pull/310)). There is no `swapon` tool to turn it on yet.

### File systems

- MFS version 4 is the default: wide inodes, files over 2 GB, dates past 2038
  ([#246]({{repo}}/pull/246), [#280]({{repo}}/pull/280);
  [design](/en/docs/design/mfsv4/)).
- MFS metadata journaling ([#251]({{repo}}/pull/251)–[#255]({{repo}}/pull/255);
  [design](/en/docs/design/journal/)), extended attributes
  ([#256]({{repo}}/pull/256); [design](/en/docs/design/xattr/)), POSIX.1e
  ACLs ([#258]({{repo}}/pull/258)–[#262]({{repo}}/pull/262)), immutable and
  append-only flags ([#249]({{repo}}/pull/249), [#257]({{repo}}/pull/257)).
- ext2, ext3 and ext4 with journal replay, extents, 64-bit and checksums
  ([#213]({{repo}}/pull/213), [#266]({{repo}}/pull/266)–[#278]({{repo}}/pull/278)).
- FAT12/16/32 read and write ([#214]({{repo}}/pull/214),
  [#218]({{repo}}/pull/218), [#265]({{repo}}/pull/265)) and exFAT
  ([#263]({{repo}}/pull/263), [#264]({{repo}}/pull/264)).
- tmpfs, which also holds POSIX shared memory ([#483]({{repo}}/pull/483)).
- `mount` and `printroot` recognise MFS version 4 file systems
  ([#524]({{repo}}/pull/524)). The ISO 9660 file system reports its mounts
  read-only ([#521]({{repo}}/pull/521)).
- MFS zeroes the old tail of a file's last block when the file grows, and
  updates the access time when a mapping references the file
  ([#491]({{repo}}/pull/491)).
- *Experimental:* multithreaded MFS with concurrent I/O
  ([#281]({{repo}}/pull/281)). The root file system runs single-threaded by
  default ([#282]({{repo}}/pull/282)).

### Drivers

- NVMe, including boot from NVMe ([#183]({{repo}}/pull/183),
  [#284]({{repo}}/pull/284)).
- USB host controllers EHCI, OHCI and xHCI, with hubs, for mass storage only
  ([#188]({{repo}}/pull/188), [#192]({{repo}}/pull/192)–[#194]({{repo}}/pull/194)).
- AHCI, and IDE with a fix for disks over 2 TB ([#274]({{repo}}/pull/274)).
- A framebuffer device, `/dev/fb0`, under UEFI.
- The disk drivers read GPT partition tables when the MBR is only
  protective, up to four partitions ([#502]({{repo}}/pull/502)).
- `virtio_blk` reports a disk geometry for every partition, so the system
  installs onto it ([#522]({{repo}}/pull/522)).
- The e1000 network driver is the one tested. The other network and audio
  drivers build for amd64 but have not been tested on it.
- PCI: 64-bit BARs, PCIe extended configuration space, write-combining
  device mappings, and `mmap()` of character devices
  ([#521]({{repo}}/pull/521)).

### Networking

- lwIP 2.2.1 with later security fixes ([#313]({{repo}}/pull/313),
  [#314]({{repo}}/pull/314)) and stability fixes
  ([#417]({{repo}}/pull/417), [#425]({{repo}}/pull/425)).
- TCP window scaling, SACK and timestamps ([#414]({{repo}}/pull/414)),
  multicast options as on NetBSD ([#429]({{repo}}/pull/429)), `accept4`
  ([#388]({{repo}}/pull/388)).
- dhcpcd updated from 6.9.3 to 10.3.1 ([#206]({{repo}}/pull/206) and
  later); the ISC DHCP client and server were removed.
- A firewall: NPF, the NetBSD packet filter, runs inside the lwIP service,
  with `npfctl`, `/dev/npf`, `/etc/rc.d/npf`, NAT and interface address
  tables ([#515]({{repo}}/pull/515)–[#518]({{repo}}/pull/518)). See
  [Networking](/en/docs/admin/network/#firewall-npf).

### POSIX

- Threads on amd64 ([#179]({{repo}}/pull/179)), with many later fixes.
- The `*at` path calls ([#382]({{repo}}/pull/382)). This changed the system
  call ABI: programs built before it must be rebuilt.
- Job control ([#399]({{repo}}/pull/399)–[#404]({{repo}}/pull/404)),
  `kqueue` ([#413]({{repo}}/pull/413)), POSIX message queues
  ([#405]({{repo}}/pull/405)).
- Real-time interfaces: signals ([#461]({{repo}}/pull/461)), semaphores
  ([#462]({{repo}}/pull/462)), asynchronous I/O ([#463]({{repo}}/pull/463)),
  priority inheritance and protection ([#472]({{repo}}/pull/472),
  [#474]({{repo}}/pull/474)), process-shared synchronization
  ([#479]({{repo}}/pull/479)), thread cancellation
  ([#481]({{repo}}/pull/481), [#488]({{repo}}/pull/488)).
- `clock_gettime` and `gettimeofday` read the TSC between ticks without a
  system call; timeouts and timers never end early; POSIX timers count in
  nanoseconds ([#493]({{repo}}/pull/493)).
- Atomic `dup2` and `dup3` ([#499]({{repo}}/pull/499)); atomic `pselect`,
  `pollts` and `paccept` ([#500]({{repo}}/pull/500)); `SEM_UNDO` for
  System V semaphores ([#501]({{repo}}/pull/501)).
- Setting the clock moves absolute real-time waits and timers with it; timed
  waits end with `EINTR` when a signal arrives and accept deadlines far in
  the future ([#505]({{repo}}/pull/505)). Timed mutex and condition waits, mutexes and
  conditions that are only zero-filled, and cancellation of process-shared
  waits ([#510]({{repo}}/pull/510), [#512]({{repo}}/pull/512)).
- Statically linked programs that use threads start up with correct
  thread-local storage ([#511]({{repo}}/pull/511)).
- Thread cancellation is acted on only before a call does its work, so a
  cancelled `read` no longer loses the data it took
  ([#527]({{repo}}/pull/527), [#531]({{repo}}/pull/531)); `sem_wait` and
  `sem_timedwait` are cancellation points on every kind of semaphore
  ([#535]({{repo}}/pull/535)).
- Process-shared objects, named semaphores and message queues are checked
  by key or descriptor, with a quota per user; their timed waits follow
  changes of the clock ([#530]({{repo}}/pull/530)). Programs linked
  statically against the older libraries and using these objects must be
  relinked.
- `confstr`, `aligned_alloc`, `getlocalename_l`, the POSIX type of
  `scandir`'s comparison function, and `setxattr` with the rest of
  `<sys/xattr.h>` ([#538]({{repo}}/pull/538), [#542]({{repo}}/pull/542)).
  The default stack limit and thread stack size are 4 MB, the size actually
  mapped.
- `tcsetpgrp` to a process group whose members have exited but not been
  reaped works, which fixes an intermittent "Cannot set tty process group" in
  `sh` on several CPUs ([#539]({{repo}}/pull/539)). `struct kevent`'s
  `udata` is a `void *`, as on NetBSD 10 ([#540]({{repo}}/pull/540)).
- Open POSIX Test Suite: {{posixPassed}} of {{posixTotal}} tests pass;
  pjdfstest: {{pjdfstestPassed}} of {{pjdfstestTotal}}. Details on the
  [POSIX page](/en/docs/reference/posix/).

### Security

- NX and no executable stacks ([#317]({{repo}}/pull/317),
  [#366]({{repo}}/pull/366)); SMEP and SMAP ([#439]({{repo}}/pull/439));
  the kernel rejects user buffers that point into kernel memory
  ([#440]({{repo}}/pull/440)–[#442]({{repo}}/pull/442)); hardened
  `sigreturn` ([#393]({{repo}}/pull/393)).
- Stack protector and `_FORTIFY_SOURCE=2` for user programs and libraries
  ([#436]({{repo}}/pull/436), [#444]({{repo}}/pull/444)).
- Address-space randomization of the stack and the `mmap` base
  ([#445]({{repo}}/pull/445)).
- Static programs are position-independent (static PIE) and load at a random
  address, with RELRO and a read-only, non-executable `.rodata`
  ([#519]({{repo}}/pull/519), [#520]({{repo}}/pull/520)). Dynamically linked
  programs and the system services still load at a fixed address.
- W^X: the code of programs and services is no longer writable, nor their
  data and heap executable, whichever way they are loaded; only the VM
  server's own code stays writable ([#525]({{repo}}/pull/525),
  [#534]({{repo}}/pull/534)). The kernel uses no
  SSE registers outside FPU switching ([#520]({{repo}}/pull/520)).
- Hardening from the POSIX and SMP audit: VM calls, `_lwp_unpark` and
  `mq_notify` check who is calling, and physical mappings are not executable
  ([#529]({{repo}}/pull/529)).
- bcrypt password hashing; `setup` asks for a root password
  ([#443]({{repo}}/pull/443)).
- OpenSSH {{openssh}} ([#446]({{repo}}/pull/446)), Mozilla CA certificates and
  `certctl` ([#447]({{repo}}/pull/447), [#448]({{repo}}/pull/448)), OpenSSL
  3.5 LTS, Heimdal Kerberos 7.8 ([#215]({{repo}}/pull/215)).

### Toolchain and userland

- LLVM/clang/lld {{llvm}} in the tree ([#200]({{repo}}/pull/200),
  [#201]({{repo}}/pull/201)), up from clang 3.6. lld replaces GNU ld; GNU
  binutils and GCC are gone ([#316]({{repo}}/pull/316),
  [#318]({{repo}}/pull/318), [#323]({{repo}}/pull/323)–[#326]({{repo}}/pull/326)).
- Many third-party components updated: SQLite (with WAL and thread safety,
  [#418]({{repo}}/pull/418), [#421]({{repo}}/pull/421)), libuv on `kqueue`
  ([#427]({{repo}}/pull/427)), BIND, tmux, less, zlib, xz, libarchive, Lua
  and others. See the [third-party inventory](/en/docs/design/third-party/).
- Manual pages ship on the ISO ([#165]({{repo}}/pull/165)); new `free(1)`
  ([#225]({{repo}}/pull/225)).
- Builds with the host's clang 22 (`build.sh -c clang-22`) link with
  `ld.lld` ([#494]({{repo}}/pull/494)), and their dynamic programs use
  `/usr/libexec/ld.elf_so` as their interpreter, so they run on the target
  ([#498]({{repo}}/pull/498)).
- `malloc` locks spin briefly, then yield the CPU, instead of spinning
  ([#514]({{repo}}/pull/514)).
- The cross clang has a MINIX target again (`__minix`, `__unix__`), links
  with lld by default, and comes with `x86_64-elf64-minix-readelf` and
  `-ld` ([#537]({{repo}}/pull/537)). The dynamic linker loads what lld
  produces by default: more than two segments, RELRO, `DT_RUNPATH`,
  `DT_FLAGS` ([#536]({{repo}}/pull/536), [#541]({{repo}}/pull/541)).
  `/etc/profile` no longer sets `LD_LIBRARY_PATH`.
- The kernel's stack traces (Shift+F9 on the console) cover processes that
  entered it through `SYSCALL` ([#509]({{repo}}/pull/509)).

### Desktop (experimental)

- A Wayland compositor (`wlcompd`), Qt 6 and LXQt, on the UEFI framebuffer
  with software rendering ([#329]({{repo}}/pull/329)–[#360]({{repo}}/pull/360)).
- KDE Plasma 6.3 on `wlcompd`, started with `startplasma`, and a graphical
  login screen, `wlgreetd`. Log Out, Restart and Shut Down work from Plasma.
  The compositor gains the clipboard, all three mouse buttons, translucency
  and KDE's shell and window-management protocols
  ([#521]({{repo}}/pull/521)).
- Opt-in: built out of tree, needs UEFI, not on the default ISO and not
  tested in CI. See the [desktop guide](/en/docs/admin/desktop/).
- Manual pages for `wlcompd(8)`, `fbcompd(8)`, `wlclient(1)`, `wlprobe(1)`
  and `wlcoreprobe(1)` ([#503]({{repo}}/pull/503)).

### Testing

- A QEMU test harness, `qemutest.py` ([#361]({{repo}}/pull/361)), run in CI on
  every pull request on 1 and 2 CPUs.
- The Open POSIX Test Suite in the tree ([#456]({{repo}}/pull/456)), run by
  hand. QEMU debugging tools ([#407]({{repo}}/pull/407)).

### Known limitations

- amd64 only. i386 does not build on `{{branch}}`; ARM has not been
  maintained since the fork.
- Tested mainly in QEMU/KVM; installs are also tested in VirtualBox.
- The installer, `setup`, installs for BIOS only, and is slow on an IDE
  disk under QEMU. See [Install to disk](/en/docs/start/install/).
- No binary package repository for amd64. `pkg_add` is in the base system;
  `pkgin` is not.
- No debugger (gdb or lldb).
- Dynamically linked programs are not PIE and have no RELRO; system
  services load at a fixed address.
- Live update, an upstream feature, does not work on amd64: its test is a
  known failure.
- No tool to enable swap; USB keyboards and mice are not supported; no UEFI
  Secure Boot.
- The GRUB entries that `amd64_hdimage.sh` writes for an EFI partition still
  read "Minix Boot".

## Lineage

| Date | Event |
|---|---|
| Oct 2005 | MINIX 3.1.0, the first MINIX 3 release |
| Feb 2012 | MINIX 3.2.0: NetBSD libc and userland, clang, experimental SMP |
| Feb 2013 | MINIX 3.2.1 |
| Sep 2014 | MINIX 3.3.0: ARM support; the last stable upstream release |
| May 2017 | MINIX 3.4.0rc6, the last upstream release candidate |
| Nov 2018 | Last upstream commit, `4db99f4`: the base of the fork |
| Mar 2026 | The fork starts |
| May 2026 | amd64 boots to a login prompt (on `master`, [#153]({{repo}}/pull/153)) |
| Jun–Dec 2026 | Development on `{{branch}}`, PRs [#154]({{repo}}/pull/154) to [#542]({{repo}}/pull/542) |

The tree also has its own
[`RELEASE_NOTES.md`]({{repo}}/blob/{{branch}}/RELEASE_NOTES.md). Apart from
an entry for the rename to {{name}} 0.1.0 (November 2026), it covers March
to early June 2026 only. These notes replace it for everything after.

For the longer story, see [history](/en/docs/learn/history/).
