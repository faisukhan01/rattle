# Rattle Web Scraper

A minimal **HTTP web scraper** written in [Rattle](https://github.com/anthropics/rattle) —
Anthropic's Rust-like, dependently typed language with end-to-end formal verification
(research preview, December 2026).

## What it does

1. Parses an `http://` URL from the command line (defaults to `http://example.com`)
2. Resolves the host — Rattle's own resolver: `/etc/hosts` first, then the servers in `/etc/resolv.conf`
3. Opens a TCP connection and sends an HTTP/1.0 `GET` request
4. Reads the response and extracts the status line, the `<title>`, and every `href="..."` link
5. Prints a deduplicated report of up to 20 links, with `/absolute` paths resolved against the page's host

## Example output

```text
$ bazel run //:web_scraper -- http://example.com
rattle-scraper: fetching http://example.com

URL:     http://example.com
Status:  HTTP/1.1 200 OK
Title:   Example Domain
Links:   1

   1. https://www.iana.org/domains/example
```

## How to build

Rattle is a research preview and targets **x86-64 Linux** (no glibc). The first
toolchain build needs a serious machine — roughly **12 cores, 32 GiB RAM, 4–6 hours** —
and is documented upstream (`rattle/README.md#building-from-source`). After that,
incremental builds take milliseconds.

```bash
# 1. Clone the Rattle toolchain next to this repo.
#    (This mirrors the documented standalone setup in anthropics/rattle, rattle/tests/outside.)
git clone https://github.com/anthropics/rattle.git ../anthropics-rattle

# 2. Build and run. Building the crate also verifies it.
bazel run //:web_scraper -- http://example.com
```

`MODULE.bazel` points the `rattle` Bazel module at `../anthropics-rattle`; a
`git_override` variant is included as a comment if you prefer fetching from GitHub.

## What Rattle actually guarantees here

The program is written in the **Rust dialect** (`#![dialect(Rust)]` in `src/main.rt`),
the same way Anthropic's own first programs (word frequency, shape report) are written:

| Machine-checked | Not guaranteed |
| --- | --- |
| Memory safety: borrow checking rules out use-after-free, dangling pointers and data races | Functional correctness — no contracts yet, so odd HTML may still be mis-parsed |
| Every string/vector access is bounds-checked at run time; a failure panics and aborts cleanly, never corrupting memory | Freedom from panics |
| Types are always initialized; destructors always run | That the response really is HTML, or that links point where they claim |

The natural next step is to move the pure helpers (`parse_url`, `extract_title`,
`extract_links`) into plain Rattle with contracts — `#[never_panics]`,
`requires`/`ensures { ... }` — and let the bundled AnTT proof checker verify them.
See the upstream [guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
for how contracts and proofs work.

## Known limits (the honest list)

- **HTTP only.** Rattle's standard library has no TLS yet, so `https://` URLs are rejected.
- HTTP/1.0 with `Connection: close`; no chunked transfer encoding; redirects are not followed.
- The response must be valid UTF-8 (`read_to_string` refuses anything else).
- Parsing is deliberately naive: it scans for `href="` rather than running a full HTML tokenizer.
- IPv6 host literals such as `[::1]` are not parsed.

## Layout

| Path | Contents |
| --- | --- |
| `src/main.rt` | The scraper: URL parsing, DNS resolution, TCP/HTTP fetch, HTML extraction, report |
| `BUILD.bazel` | The `rattle_binary` rule |
| `MODULE.bazel` | Bazel module wiring to the Rattle toolchain |
| `.bazelversion`, `.bazelrc` | Bazel pinning, mirroring upstream `tests/outside` |

## License

Apache-2.0 (SPDX headers in the sources), matching upstream Rattle.
