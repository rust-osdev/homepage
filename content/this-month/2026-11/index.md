+++
title = "This Month in Rust OSDev: November 2026"
date = 2026-12-01

[extra]
month = "November 2026"
editors = ["phil-opp"]
+++

Welcome to a new issue of _"This Month in Rust OSDev"_. In these posts, we give a regular overview of notable changes in the Rust operating system development ecosystem.

<!-- more -->

This series is openly developed [on GitHub](https://github.com/rust-osdev/homepage/). Feel free to open pull requests there with content you would like to see in the next issue. If you find some issues on this page, please report them by [creating an issue](https://github.com/rust-osdev/homepage/issues/new) or using our <a href="#comment-form">_comment form_</a> at the bottom of this page.

Please submit interesting posts and projects for the next issue by commenting on the [draft pull request](https://github.com/rust-osdev/homepage/pulls) or via a PR [on GitHub](https://github.com/rust-osdev/homepage/).

<span class="gray">
Disclaimer: Automated scripts and AI assistance were used for collecting and categorizing links.
Everything was proofread and checked manually, with many manual tweaks.
</span>


<!--
    This is a draft for the upcoming "This Month in Rust OSDev (November 2026)" post.
    Feel free to create pull requests against the `next` branch to add your
    content here.
    Please take a look at the past posts on https://rust-osdev.com/ to see the
    general structure of these posts.
-->

## Announcements, News, and Blog Posts

Here we collect news, blog posts, etc. related to OS development in Rust.

<!--
Please follow this template:

- [Title](https://example.com)
  - (optional) Some additional context
-->

<span class="gray">No content was submitted for this section this month.</span>

## Infrastructure and Tooling

In this section, we collect recent updates to `rustc`, `cargo`, and other tooling that are relevant to Rust OS development.

<!--
    Please use the following template:

- [Title](https://example.com)
  - (optional) Some additional context
-->

<span class="gray">No content was submitted for this section this month.</span>

## `rust-osdev` Projects

In this section, we give an overview of notable changes to the projects hosted under the [`rust-osdev`](https://github.com/rust-osdev/about) organization.

<!--
    Please use the following template:

    ### [`repo_name`](https://github.com/rust-osdev/repo_name)
    <span class="maintainers">Maintained by [@maintainer_1](https://github.com/maintainer_1)</span>

    The `repo_name` crate ...<<short introduction>>...

    We merged the following changes this month:
    <<changelog, either in list or text form>>
-->

### [`acpi`](https://github.com/rust-osdev/acpi)
<span class="maintainers">Maintained by [@IsaacWoods](https://github.com/IsaacWoods)</span>

The `acpi` repository contains crates for parsing the ACPI tables – data structures that the firmware of modern computers uses to relay information about the hardware to the OS.

This month, we published [`v7.0.0-pre2`](https://crates.io/crates/acpi/7.0.0-pre2), a second pre-release of the upcoming `v7.0.0`. We merged the following changes:

- [Add types for parsing DMAR](https://github.com/rust-osdev/acpi/pull/370)
- [Add simple docs for DMAR table.](https://github.com/rust-osdev/acpi/pull/374)
- [Fix SRAT entry layout and SLIT distance lookup](https://github.com/rust-osdev/acpi/pull/381)
- [Rework GAS accesses to fixed register blocks](https://github.com/rust-osdev/acpi/pull/373)
- [AML fixes found running laptops' battery methods](https://github.com/rust-osdev/acpi/pull/377)
- [aml: Fix Divide argument order, and report error in division by zero](https://github.com/rust-osdev/acpi/pull/375)
- [Release object token around field writes in `do_store`](https://github.com/rust-osdev/acpi/pull/376)
- [aml: A store into a buffer keeps the buffer's length](https://github.com/rust-osdev/acpi/pull/379)
- [Improve CopyObject handling.](https://github.com/rust-osdev/acpi/pull/382)

Thanks to [@ogoffart](https://github.com/ogoffart), [@martin-hughes](https://github.com/martin-hughes), [@gierens](https://github.com/gierens), [@lexoliu](https://github.com/lexoliu), and [@eternalcomet](https://github.com/eternalcomet) for their contributions!

### [`x86_64`](https://github.com/rust-osdev/x86_64)
<span class="maintainers">Maintained by [@phil-opp](https://github.com/phil-opp), [@josephlr](https://github.com/orgs/rust-osdev/people/josephlr), and [@Freax13](https://github.com/orgs/rust-osdev/people/Freax13)</span>

The `x86_64` crate provides various abstractions for `x86_64` systems, including wrappers for CPU instructions, access to processor-specific registers, and abstraction types for architecture-specific structures such as page tables and descriptor tables.

We merged the following changes this month:

- [Add Flexible Return and Event Delivery support](https://github.com/rust-osdev/x86_64/pull/630)
- [Make ranges jump address space gaps](https://github.com/rust-osdev/x86_64/pull/622)
- [Don't mark the `popfq` in `rflags::write_raw` as `preserves_flags`](https://github.com/rust-osdev/x86_64/pull/628)
- [Use `set_bit_to` alias from bit_field 0.10.4 to avoid name collision warning](https://github.com/rust-osdev/x86_64/pull/632)

Thanks to [@llp42](https://github.com/llp42) and [@Amir1453](https://github.com/Amir1453) for their contributions!

### [`uefi-rs`](https://github.com/rust-osdev/uefi-rs)
<span class="maintainers">Maintained by [@nicholasbishop](https://github.com/nicholasbishop) and [@phip1611](https://github.com/phip1611)</span>

`uefi` makes it easy to develop Rust software that leverages safe, convenient,
and performant abstractions for UEFI functionality.

We merged the following changes this month:

- [release: uefi-raw-0.18.0, uefi-0.42.0](https://github.com/rust-osdev/uefi-rs/pull/2160)
- New protocols and APIs:
  - [Add EdidOverride protocol](https://github.com/rust-osdev/uefi-rs/pull/2116)
  - [uefi-raw: add Tcp6Protocol definition](https://github.com/rust-osdev/uefi-rs/pull/2131)
  - [uefi-raw: add PciIoProtocol definition](https://github.com/rust-osdev/uefi-rs/pull/2133)
  - [uefi-raw: add SMBIOS, Security, and StatusCode PI protocols](https://github.com/rust-osdev/uefi-rs/pull/2134)
  - [uefi-raw: add event group and configuration table GUIDs](https://github.com/rust-osdev/uefi-rs/pull/2132)
  - [uefi-raw: move PartitionInfo types from uefi](https://github.com/rust-osdev/uefi-rs/pull/2130)
  - [uefi: add boot::{un,}install_multiple_protocol_interfaces](https://github.com/rust-osdev/uefi-rs/pull/2142)
  - [uefi: SNP: make SimpleNetwork safer and easier to use](https://github.com/rust-osdev/uefi-rs/pull/2151)
  - [uefi: add CString16::pop](https://github.com/rust-osdev/uefi-rs/pull/2122)
  - [uefi: add jiff10 feature for the 1.0.0 release](https://github.com/rust-osdev/uefi-rs/pull/2137)
  - [uefi: panic_handler: report panics via the logger if one is set up](https://github.com/rust-osdev/uefi-rs/pull/2150)
- Fixes:
  - [uefi: fix out-of-bounds read when copying a device path node](https://github.com/rust-osdev/uefi-rs/pull/2155)
  - [uefi-raw: fixes from the UEFI 2.11 audit](https://github.com/rust-osdev/uefi-rs/pull/2138)
  - [uefi-raw, uefi: ResetSystem may return after ExitBootServices()](https://github.com/rust-osdev/uefi-rs/pull/2156)
  - [Fix time zone sign, SNP pointer types, and smaller issues](https://github.com/rust-osdev/uefi-rs/pull/2136)
  - [uefi: mem: bump memory map slack from 8 to 32 entries](https://github.com/rust-osdev/uefi-rs/pull/2143)
  - [uefi: preserve the leading separator in Path::parent](https://github.com/rust-osdev/uefi-rs/pull/2118)
  - [uefi: make fs::Path repr(transparent)](https://github.com/rust-osdev/uefi-rs/pull/2157)
- Documentation:
  - [book: Add debugging how-to](https://github.com/rust-osdev/uefi-rs/pull/2152)
  - [uefi: document GOP framebuffer use after ExitBootServices](https://github.com/rust-osdev/uefi-rs/pull/2159)
  - [uefi: complete safety docs and replace remaining generic safety comments](https://github.com/rust-osdev/uefi-rs/pull/2154)
  - [treewide: replace placeholder safety comments with real justifications](https://github.com/rust-osdev/uefi-rs/pull/2149)
- [Bump MSRV to 1.95 and drop dep on cfg_if](https://github.com/rust-osdev/uefi-rs/pull/2125)

<!-- Chore PRs: -->
<!-- - [Temporarily disable clippy::absolute_paths](https://github.com/rust-osdev/uefi-rs/pull/2119) -->
<!-- - [nix: bump rust toolchain](https://github.com/rust-osdev/uefi-rs/pull/2128) -->
<!-- - [renovate: Only update in-range deps via lock file maintenance](https://github.com/rust-osdev/uefi-rs/pull/2129) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/uefi-rs/pull/2115) -->
<!-- - [chore(deps): update crate-ci/typos action to v1.52.0](https://github.com/rust-osdev/uefi-rs/pull/2117) -->
<!-- - [chore(deps): update crate-ci/typos action to v1.52.2](https://github.com/rust-osdev/uefi-rs/pull/2120) -->
<!-- - [chore(deps): update rust crate clap to v4.6.10](https://github.com/rust-osdev/uefi-rs/pull/2123) -->
<!-- - [uefi-test-runner: make the SNP test independent of other network tests](https://github.com/rust-osdev/uefi-rs/pull/2146) -->
<!-- - [xtask, ci: update OVMF to edk2-stable202611 and QEMU, re-enable aarch64 HTTPS test](https://github.com/rust-osdev/uefi-rs/pull/2147) -->
<!-- - [doc: add AGENTS.md](https://github.com/rust-osdev/uefi-rs/pull/2153) -->
<!-- - [chore(deps): update crate-ci/typos action to v1.53.0](https://github.com/rust-osdev/uefi-rs/pull/2163) -->
<!-- - [fix(deps): update rust crate mbrman to 0.7.0](https://github.com/rust-osdev/uefi-rs/pull/2164) -->

Thanks to [@dholmesm](https://github.com/dholmesm), [@the-shank](https://github.com/the-shank), [@RavuAlHemio](https://github.com/RavuAlHemio), and [@bfjelds](https://github.com/bfjelds) for their contributions!

### [`virtio-spec-rs`](https://github.com/rust-osdev/virtio-spec-rs)
<span class="maintainers">Maintained by [@mkroening](https://github.com/mkroening)</span>

The `virtio-spec` crate provides definitions from the Virtual I/O Device (VIRTIO) specification.
This project aims to be unopinionated regarding actual VIRTIO drivers that are implemented on top of this crate.

We merged the following changes this month:

- [feat: Replace allocator-api2 with stable allocator API](https://github.com/rust-osdev/virtio-spec-rs/pull/47)
  - The `nightly` Cargo feature has been removed.
- [chore: Release version 0.5.0](https://github.com/rust-osdev/virtio-spec-rs/pull/48)

### [`ovmf-prebuilt`](https://github.com/rust-osdev/ovmf-prebuilt)
<span class="maintainers">Maintained by [@nicholasbishop](https://github.com/nicholasbishop) and [@phil-opp](https://github.com/phil-opp)</span>

The `ovmf-prebuilt` project provides pre-built [edk2](https://github.com/tianocore/edk2) releases to make it easier to set up OVMF. We merged the following changes this month:

- [xtask: Pin SWIG below 4.5 for the pylibfdt build](https://github.com/rust-osdev/ovmf-prebuilt/pull/372)
- [release: 0.2.10 with edk2-stable202608-r1 and edk2-stable202611-r1](https://github.com/rust-osdev/ovmf-prebuilt/pull/374)

<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/359) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/360) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/363) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/364) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/366) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/368) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/369) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/370) -->
<!-- - [chore(deps): lock file maintenance](https://github.com/rust-osdev/ovmf-prebuilt/pull/371) -->
<!-- - [chore(deps): update actions/checkout action to v7](https://github.com/rust-osdev/ovmf-prebuilt/pull/319) -->

## Other Projects

In this section, we describe updates to Rust OS projects that are not directly related to the `rust-osdev` organization. Feel free to [create a pull request](https://github.com/rust-osdev/homepage/pulls) with the updates of your OS project for the next post.

<!--
    Please use the following template:

    ### [`owner_name/repo_name`](https://github.com/rust-osdev/owner_name/repo_name)
    <span class="maintainers">(Section written by [@your_github_name](https://github.com/your_github_name))</span>

    ...<<your project updates>>...
-->

### [`phip1611/tar-no-std`](https://github.com/phip1611/tar-no-std)
<span class="maintainers">(Section written by [@phip1611](https://github.com/phip1611))</span>

_Reads Tar archives in `no_std` environments with zero allocations, for example
an initial ramdisk in a kernel._

[`v0.6.0`](https://github.com/phip1611/tar-no-std/releases/tag/v0.6.0) makes
the crate work with many more real-world archives and environments. Archives
that do not fit into memory can now be read block by block: `TarStreamReader`
pulls blocks from a `BlockSource`, such as a flash device, and
`TarStreamParser` processes blocks that are pushed to the caller, for example
by an interrupt handler or a network stack.

Archives from GNU tar's default format, busybox, and Python's `tarfile` now
work, as GNU long names and PAX `path` records of up to 256 bytes are applied
for long or non-ASCII paths. Features that are not supported yet, such as
sparse files or files larger than 8 GiB, are reported as errors instead of
returning wrong data. Also, `mtime` is now parsed as octal, as the Tar format
requires, instead of as decimal.

The release has breaking changes, most notably `TarArchive` implementing
`TryFrom<Box<[u8]>>` instead of a panicking `From`, and
`ArchiveEntry::posix_header` borrowing the archive instead of the entry. The
[changelog](https://github.com/phip1611/tar-no-std/blob/main/CHANGELOG.md) has
all details.

Thanks to [@AlixANNERAUD](https://github.com/AlixANNERAUD) for their first
contributions, including the streaming parser!

### [`TheUnkn0wnC0DE/ESP32-OS`](https://github.com/TheUnkn0wnC0DE/ESP32-OS)
<span class="maintainers">(Section written by [@TheUnkn0wnC0DE](https://github.com/TheUnkn0wnC0DE))</span>

ESP32-OS is a KolibriOS-compatible OS for the ESP32-P4 (RISC-V) written in Rust on top of ESP-IDF. It reimplements the KolibriOS system functions, so original KolibriOS C programs run unchanged after a recompile. Version 1.0.5 was released this month with Ogg Vorbis playback and an app store that downloads Doom and Quake from the latest GitHub release with a SHA-256 check. The NetSurf browser with QuickJS-ng, a PDF viewer and a touch desktop are included; it installs with a web flasher.

The project was developed with Claude Code.

![ESP32-OS desktop](https://raw.githubusercontent.com/TheUnkn0wnC0DE/ESP32-OS/main/docs/press/desktop_start_menu.png)


## Join Us?

Are you interested in Rust-based operating system development? Our `rust-osdev` organization is always open to new members and new projects. Just let us know if you want to join! A good way to get in touch is our [Zulip chat](https://rust-osdev.zulipchat.com).
