+++
title = "Zig language mirror service started (beta)"
date = 2026-03-01
+++

WIDE Tsukuba NOC launched a beta mirror for [Zig](https://ziglang.org/) on February 27, 2026. The Zig maintainers [added the mirror to the community list](https://github.com/ziglang/www.ziglang.org/pull/590) on February 28.

**Update on December 18, 2026** — On March 12, 2026, the maintainers [removed our mirror from the list](https://github.com/ziglang/www.ziglang.org/pull/590#issuecomment-4046712047) after some downloads failed partway through. See the [Zig mirror service page](/en/zig-mirror/) for the current status and direct download instructions.

## Why we launched the mirror

The Zig Software Foundation, which operates the Zig language project, announced a migration from AWS binary hosting to self-hosting due to rising costs: [Migrating to Self-Hosting: Why We Did It and How](https://ziglang.org/news/migrate-to-self-hosting/).

At launch, downloads from Japan could be slow. In March 2026, DNS records suggested that [Hetzner](https://www.hetzner.com/) hosted `ziglang.org` in Germany, and latency from Japan was several hundred milliseconds.

For at least automated tooling, Zig strongly recommends using community mirrors with signature verification. Hosting community mirror servers is also encouraged.

The list of community mirrors is available at [https://ziglang.org/download/community-mirrors.txt](https://ziglang.org/download/community-mirrors.txt), but many entries appear to be private CDN/rental hosts or home-server-like environments, and because many are run by individuals, mirror availability seems to fluctuate significantly.

Also, in practice, mirrors are often selected randomly from `community-mirrors.txt`, and there is no global load-balancing layer such as one built with [mirrorbits](https://github.com/videolabs/mirrorbits). As a result, downloads from outside Japan can in some cases become slower rather than faster. Actual behavior also depends on each client implementation. WIDE Project has relatively strong international connectivity, so we still expect some practical benefit, but we hope ZSF will eventually provide or encourage region-aware selection and a mirrorbits-like global load-balancing mechanism.

Even with these limitations, by joining this ecosystem, WIDE Tsukuba NOC can offer a certain level of continuity[^1] and provide a high-speed mirror backed by the WIDE Project backbone. We believe this can contribute, however modestly, to the future growth of the Zig language.

## Why it is separate from our FTP service

Ideally, this kind of mirror service would be provided through our existing [FTP mirror server](/en/ftp-server/). However, this service has special requirements, such as per-build mirroring and parsing request paths to construct upstream (`ziglang.org`) URLs, so we publish it as an independent service.

In practice, "proxy" is more accurate than "mirror." The response to the first request can take a very long time[^2], but subsequent requests become faster by using cached data.

[^1]: This does not guarantee anything.

[^2]: It can take around three minutes.
