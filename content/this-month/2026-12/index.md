+++
title = "This Month in Rust OSDev: December 2026"
date = 2027-01-01

[extra]
month = "December 2026"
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
    This is a draft for the upcoming "This Month in Rust OSDev (December 2026)" post.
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

<span class="gray">No content was submitted for this section this month.</span>

## Other Projects

In this section, we describe updates to Rust OS projects that are not directly related to the `rust-osdev` organization. Feel free to [create a pull request](https://github.com/rust-osdev/homepage/pulls) with the updates of your OS project for the next post.

<!--
    Please use the following template:

    ### [`owner_name/repo_name`](https://github.com/rust-osdev/owner_name/repo_name)
    <span class="maintainers">(Section written by [@your_github_name](https://github.com/your_github_name))</span>

    ...<<your project updates>>...
-->

### [`justapps-it/justOS`](https://github.com/justapps-it/justOS)
<span class="maintainers">(Section written by [@matthias-peterlini](https://github.com/matthias-peterlini))</span>

[justOS](https://justos.dev) is an x86-64 operating system written from scratch in Rust, with no third-party crates (only `core` and `alloc`). It has its own BIOS and UEFI loaders, kernel, file system (JustFS), drivers and desktop, and uses about 60 MiB of RAM after boot. A Linux compatibility layer with a Wayland compositor in the kernel runs Firefox ESR, GTK 3, LibreOffice, GIMP and Blender, and Wine 10 runs Windows programs.

This month justOS went from 0.14 to 0.16:

- Secure Boot through shim and MokManager, with a signed loader and a verified kernel.
- Intel Wi-Fi (`iwlwifi`, AX200 to AX211).
- Laptop touchpads (I2C DesignWare, HID over I2C, with gestures).
- FAT and exFAT read and write, and NTFS read.
- TCP and UDP loopback.
- A new UI toolkit across the whole desktop, a new lock screen and split windows.
- Wine: symbolic links and junctions, and `services.exe` in session 0, which gets AutoCAD as far as its licence service.

[Website](https://justos.dev) · [Repository](https://github.com/justapps-it/justOS) · [Releases](https://github.com/justapps-it/justOS/releases)



## Join Us?

Are you interested in Rust-based operating system development? Our `rust-osdev` organization is always open to new members and new projects. Just let us know if you want to join! A good way to get in touch is our [Zulip chat](https://rust-osdev.zulipchat.com).
