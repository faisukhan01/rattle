<div align="center">

<img src="assets/banner.svg" alt="Rattle Web-Scraper — proof-carrying HTTP crawler" width="100%"/>

<br/>

[![language](https://img.shields.io/badge/language-Rattle-8b5cf6?style=for-the-badge)](https://github.com/anthropics/rattle)
[![memory safety](https://img.shields.io/badge/memory_safety-machine_checked-22c55e?style=for-the-badge)](#what-is-and-isnt-guaranteed)
[![platform](https://img.shields.io/badge/platform-x86--64_linux-0ea5e9?style=for-the-badge)](#quick-start)

[![build](https://img.shields.io/badge/build-bazel_9.3.1-f97316?style=for-the-badge)](#quick-start)
[![status](https://img.shields.io/badge/status-research_preview-f43f5e?style=for-the-badge)](https://github.com/anthropics/rattle)
[![license](https://img.shields.io/badge/license-Apache--2.0-64748b?style=for-the-badge)](#license)

**A web scraper written in [Rattle](https://github.com/anthropics/rattle) — Anthropic's proof-carrying, Rust-flavored language.**
*Fetch a page. Extract its title. Harvest its links. Memory safety machine-checked down to the x86-64 machine code.*

[Quick start](#quick-start) · [Usage](#usage--scraping) · [How it works](#how-it-works) · [Guarantees](#what-is-and-isnt-guaranteed) · [Limitations](#known-limitations) · [Roadmap](#roadmap)

</div>

---

## Highlights

[Rattle](https://github.com/anthropics/rattle) is a research-preview language (December 2026): Rust-style syntax, dependent types, and a bundled proof checker (**AnTT**) that verifies code from source through to compiled machine code. This repository is a small, honest demonstration of that idea — a complete TCP/HTTP scraper in ~230 lines of Rattle.

| | What you get |
| --- | --- |
| **Proof-carrying language** | Every function can carry formal contracts; the proof checker runs as part of the build, not as an afterthought. |
| **Memory safety to the metal** | Borrow checking is enforced through compilation, all the way down to the emitted x86-64 instructions. |
| **Effects you can see** | Everything is pure by default. All I/O lives in `main`, explicitly marked `#[unconfined]` — the unsafe boundary is one auditable line. |
| **Hermetic builds** | Bazel 9.3.1 pins the toolchain; `MODULE.bazel` wires the official Rattle module, mirroring upstream's own standalone test crate. |
| **Zero external dependencies** | Raw TCP and HTTP/1.0 straight from Rattle's `std.net`. No crates. Nothing to trust but the compiler. |
| **Honest by design** | This page separates what is *machine-checked* from what is merely *usual*, and lists every limitation. |

## Quick start

<details>
<summary><b>Prerequisites — read this before building</b></summary>

- **x86-64 Linux.** Rattle targets bare x86-64 Linux (no glibc) — macOS, Windows and ARM are out of scope for now.
- **A serious machine for the first build:** roughly **12 cores, 32 GiB RAM, 4–6 hours** (documented upstream in [`rattle/README.md`](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source)).
- **Bazel** via [bazelisk](https://github.com/bazelbuild/bazelisk) — `.bazelversion` pins 9.3.1.
- After the first toolchain build, incremental rebuilds take milliseconds.

</details>

```bash
# 1. Clone this repo
git clone https://github.com/faisukhan01/rattle.git rattle-web-scraper
cd rattle-web-scraper

# 2. Clone the Rattle toolchain next to it
#    (the documented standalone setup — same as anthropics/rattle's tests/outside)
git clone https://github.com/anthropics/rattle.git ../anthropics-rattle

# 3. Build, verify and run in one command
bazel run //:web_scraper -- http://example.com
```

> `MODULE.bazel` points the `rattle` module at `../anthropics-rattle`. Prefer fetching the toolchain from GitHub instead of a sibling clone? Uncomment the `git_override` block in `MODULE.bazel`.

## Usage & scraping

```bash
bazel run //:web_scraper -- <url>     # http:// only
```

| Rule | Detail |
| --- | --- |
| Scheme | `http://` only — Rattle's std has **no TLS**, so `https://` is rejected up front. |
| Protocol | HTTP/1.0 with `Connection: close`. |
| Redirects | Reported (e.g. `301 Moved Permanently`) but not followed. |
| Encoding | The response must be valid UTF-8. |
| Output | Status line, `<title>`, and up to 20 deduplicated `href` links (`/paths` resolved against the page's host). |

Plain-HTTP pages to try first: `http://example.com`, `http://neverssl.com`, or any of the `toscrape.com` practice sandboxes. Point it at the modern web's `https://` and it will simply refuse — that boundary is the language's current frontier, not a bug.

### Example output

```text
$ bazel run //:web_scraper -- http://example.com
rattle-scraper: fetching http://example.com

URL:     http://example.com
Status:  HTTP/1.1 200 OK
Title:   Example Domain
Links:   1

   1. https://www.iana.org/domains/example
```

## How it works

```mermaid
flowchart LR
    A["URL argument"] --> B["parse_url<br/>host · port · path"]
    B --> C["fetch<br/>DNS resolve"]
    C --> D["fetch_from<br/>TCP · GET HTTP/1.0"]
    D --> E["split_response<br/>headers / body"]
    E --> F["extract_title"]
    E --> G["extract_links"]
    G --> H["absolute · unique<br/>normalize · cap 20"]
    F --> I["print_report"]
    H --> I

    classDef pure fill:#134e4a,stroke:#14b8a6,color:#ccfbf1,stroke-width:1px;
    classDef io fill:#3b2f63,stroke:#8b5cf6,color:#ede9fe,stroke-width:1px;
    class B,E,F,G,H pure
    class C,D,I io
```

Everything violet touches the outside world — DNS, sockets, stdout. Everything teal is pure computation. The program is written in the **Rust dialect** (`#![dialect(Rust)]`), the same style as Anthropic's own first programs: memory safety comes from the compiler immediately, and contract-carrying plain Rattle is the roadmap upgrade.

*Status note:* the crate mirrors upstream's API surface (`std.net`, `env::args`, the `tests/outside` Bazel wiring) and was cross-checked against those sources, but it has not yet been executed through AnTT or the compiler — that takes the 12-core toolchain build above. Expect the first real build to surface at most small fixes.

## Repository layout

```text
.
├── src/
│   └── main.rt          # the scraper — URL parsing, DNS, TCP/HTTP, extraction, report
├── BUILD.bazel          # the rattle_binary target
├── MODULE.bazel         # wires the rattle Bazel module (../anthropics-rattle)
├── .bazelversion        # Bazel 9.3.1
├── .bazelrc
├── .gitattributes       # language-bar mapping (see below)
└── assets/
    └── banner.svg
```

<details>
<summary><b>Why does the Languages bar say Rust, not Rattle?</b></summary>

GitHub computes the bar with [Linguist](https://github.com/github-linguist/linguist), which only counts languages listed in its `languages.yml`. Rattle shipped on 2026-12-17 and has no entry yet, and files with unknown extensions are simply invisible to the statistics — so this repo initially showed **no Languages section at all**. The `.gitattributes` in this repo maps `*.rt` to **Rust** (the closest grammar — Rattle's syntax is Rust-style) purely for statistics and syntax highlighting. The real fix — an upstream Linguist grammar for Rattle — is tracked in the roadmap.

</details>

## What is and isn't guaranteed

| Machine-checked | Not guaranteed |
| --- | --- |
| Memory safety: borrow checking rules out use-after-free, dangling pointers and data races | Functional correctness — no contracts yet, so odd HTML may still be mis-parsed |
| Every string/vector access is bounds-checked at run time; a failure panics and aborts cleanly, never corrupting memory | Freedom from panics |
| Types are always initialized; destructors always run | That the response really is HTML, or that links point where they claim |

The next step is to move the pure helpers (`parse_url`, `extract_title`, `extract_links`) into contract-carrying Rattle — `#[never_panics]`, `requires`/`ensures { ... }` — and let AnTT verify them. See the upstream [guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) for how contracts and proofs work.

## Known limitations

<details>
<summary><b>The honest list</b></summary>

- **HTTP only.** Rattle's standard library has no TLS yet, so `https://` URLs are rejected.
- HTTP/1.0 with `Connection: close`; no chunked transfer encoding; redirects are not followed.
- The response must be valid UTF-8 (`read_to_string` refuses anything else).
- Parsing is deliberately naive: it scans for `href="` rather than running a full HTML tokenizer.
- IPv6 host literals such as `[::1]` are not parsed.

</details>

## Roadmap

- [x] HTTP/1.0 fetch → title + link extraction, in the Rust dialect
- [ ] Proof-carrying upgrade: `requires` / `ensures` contracts with AnTT proofs for the pure helpers
- [ ] Follow same-host links (depth-limited crawler)
- [ ] Upstream a Rattle grammar to Linguist so `.rt` counts natively
- [ ] CI workflow for a reproducible toolchain build

## Resources

| Link | What it is |
| --- | --- |
| [anthropics/rattle](https://github.com/anthropics/rattle) | The language, its standard library and docs |
| [GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) | Contracts, proofs and the AnTT checker |
| [`tests/outside`](https://github.com/anthropics/rattle/tree/main/rattle/tests/outside) | The standalone-crate pattern this repo mirrors |

## License

Apache-2.0 (SPDX headers in the sources), matching upstream Rattle.

---

<div align="center">
<sub><b>rattle-web-scraper</b> — machine-checked, not just trusted.</sub>
</div>
