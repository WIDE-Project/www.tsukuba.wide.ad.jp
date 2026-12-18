+++
title = "Zig Community Mirror Service (Experimental)"
+++

WIDE Tsukuba NOC provides an experimental mirror of [Zig](https://ziglang.org/) archives and signatures at `zig.tsukuba.wide.ad.jp`.

## Listing status

On March 12, 2026, the Zig maintainers [removed our mirror](https://github.com/ziglang/www.ziglang.org/pull/590#issuecomment-4046712047) from the [community mirror list](https://ziglang.org/download/community-mirrors.txt) after some downloads failed partway through. As of December 18, 2026, the mirror remains unlisted and is available for direct downloads.

## How to download

Find the filename on the [Zig download page](https://ziglang.org/download/) and append it to `https://zig.tsukuba.wide.ad.jp/`. Append `.minisig` to the archive URL to download the signature.

For example, these are the URLs for Zig 0.17.1 for Linux x86_64.

- `https://zig.tsukuba.wide.ad.jp/zig-x86_64-linux-0.17.1.tar.xz`
- `https://zig.tsukuba.wide.ad.jp/zig-x86_64-linux-0.17.1.tar.xz.minisig`

**Always verify the minisign signature with the public key on the Zig download page before using an archive.** Check that the `file:` field in the verified comment matches the filename you requested. See [Zig’s instructions for using mirrors](https://ziglang.org/download/community-mirrors/) for details.

If a file is not in the cache, the first request may take some time. If a download fails, try another mirror from the list.

## Software

We launched the service using [go-mirror-zig](https://github.com/SavaLione/go-mirror-zig). We thank its author, Savelii Pototskii.
