# Awesome Blood 🩸 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated blood bank of resources, libraries, tools, transfusions, stories, and projects for **Blood** — Anomaly's *"stupidly fast language for building anything."*

Zero `unsafe`. No garbage collector. No lifetime gymnastics. Typed effects (`needs` / `fails`), structured concurrency, built-in model checking, millisecond incremental checks, and enough batteries to power a whole lab.

> [!NOTE]
> Blood is early pre-alpha and evolves fast with no backward compatibility guarantees before 1.0. This list tracks the Anomaly Blood language ecosystem (not unrelated projects sharing the name).

## Contents

- [Official](#official)
- [Documentation & Learning](#documentation--learning)
- [First-Party CLI Tools](#first-party-cli-tools)
- [First-Party Packages](#first-party-packages)
  - [Data Formats](#data-formats)
  - [Compression & Archives](#compression--archives)
  - [Databases](#databases)
  - [Networking](#networking)
  - [Text & Search](#text--search)
  - [Collections & Numbers](#collections--numbers)
  - [Cryptography](#cryptography)
  - [Interfaces](#interfaces)
  - [Graphics, Audio & Time](#graphics-audio--time)
  - [Systems & Testing](#systems--testing)
- [Blood Transfusions](#blood-transfusions)
- [Toolchains & Experiments](#toolchains--experiments)
- [Editor & IDE Support](#editor--ide-support)
- [Community Libraries & Frameworks](#community-libraries--frameworks)
- [Community Applications & CLI Tools](#community-applications--cli-tools)
- [Games & Demos](#games--demos)
- [Stories & Field Notes](#stories--field-notes)
- [Community & Ecosystem](#community--ecosystem)
- [Drop Your Blood](#drop-your-blood)

## Official

Straight from the source at Anomaly.

- [blood-lang.org](https://blood-lang.org) - Official website for the Blood programming language.
- [anomalyco/blood](https://github.com/anomalyco/blood) - Official self-hosting compiler, standard library, first-party packages, and CLI tools.
- [anomalyco/blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible, zero-unsafe Blood benchmarks against Rust, C, C++, Go, Zig, and Rattle.
- [anomalyco/blood-watch](https://github.com/anomalyco/blood-watch) - Track public Blood repositories on GitHub, written in Blood.
- [anomalyco/bpack](https://github.com/anomalyco/bpack) - Build Linux OCI images from Dockerfiles in Blood without Docker, BuildKit, or a daemon.
- [anomalyco/casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS, written in Blood.
- [anomalyco/crypt](https://github.com/anomalyco/crypt) - Fast, private desktop and browser email client written in Blood.
- [anomalyco/homebrew-tap](https://github.com/anomalyco/homebrew-tap) - Official Homebrew tap for installing Anomaly tools including `blood-tools`.
- [anomalyco/thermite](https://github.com/anomalyco/thermite) - Infrastructure as code for agents, with a Blood library.
- [anomalyco/thorn](https://github.com/anomalyco/thorn) - Package manager and build system with JavaScript recipes, written in Blood.
- [anomalyco/thorn-packages](https://github.com/anomalyco/thorn-packages) - Default package registry for Thorn.
- [Blood Coding Agent Skill](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) - Concise language reference and workflow instructions built for AI coding agents.
- [Blood Hex](https://anoma.ly/hex/blood) - Interactive Blood Hex `4.0.0-beta.5` rewrite of local voice dictation for macOS on Apple silicon.
- [Blood Releases](https://github.com/anomalyco/blood/releases) - Official compiler releases, including `v0.0.23`, `v0.0.24`, and experimental Windows x86_64 builds.

## Documentation & Learning

Know your blood type before you ship.

### Official Guides & Reference Cards

Built directly into the `blood` CLI (`blood guide <topic>`) and readable online:

- [Blood Guides Index](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Overview of all built-in offline reference cards (`language`, `ownership`, `effects`, `bytes`, `packages`, `concurrency`, `testing`, `ui`, `perf`, `ffi`, `style`, `naming`, `traps`).
- [Bytes Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/bytes.md) - Bytes, slices, `str` versus `Vec<u8>`, copies versus borrows, UTF-8, and `Reader`/`Writer`.
- [Language Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/language.md) - Syntax, types, structs, enums, pattern matching, traits, generics, loops, closures, and visibility.
- [Naming Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/naming.md) - Canonical vocabulary, lookup and ownership suffixes, predicates, and avoiding stutter.
- [Ownership Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ownership.md) - Borrows, `mut`/`move` at call sites, linear types, views, and the clone ladder.
- [Packages Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md) - `package.blood`, `workspace.blood`, `blood pkg`, `blood toolchain`, and first-party packages.
- [Effects Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md) - Typed effects (`needs`/`fails`/`provide`), `try`/`catch`, `?`/`??`, `defer`/`errdefer`, and diagnostics.
- [Concurrency Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/concurrency.md) - `Tasks`, `PoolTasks`, scoped parallelism, channels, `Mutex`, atomics, and cancellation.
- [Testing & Verification Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/testing.md) - `test` blocks, `MemFs`, deterministic simulation, property testing, and `pkg/verify` model checking.
- [Traps Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/traps.md) - Common compiler and runtime traps, CLI refusals, and current language gaps.
- [UI & TUI Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ui.md) - Building native GPU-rendered desktop/mobile/web UIs with `pkg/ui` and terminal apps with `pkg/tui`.
- [Performance Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/perf.md) - Profiling, benchmarking, `@budget`, `@overflow`, SIMD, and avoiding hidden clones.
- [FFI & WebAssembly Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ffi.md) - C interop, `extern service`, `@export`, `abi.C`, library builds, and WebAssembly targets.
- [Ownership Specification](https://github.com/anomalyco/blood/blob/dev/docs/features/ownership-spec.md) - The sixteen ownership rules with accepted and rejected example programs.
- [Blood Style Guide](https://github.com/anomalyco/blood/blob/dev/docs/style.md) - House style, naming, folders, visibility, APIs, build DSLs, and linting.
- [Blood Defaults](https://github.com/anomalyco/blood/blob/dev/docs/blood-defaults.md) - Runtime and standard library defaults, trade-offs, and how to override them.
- [Build Targets](https://github.com/anomalyco/blood/blob/dev/docs/targets.md) - Supported `--target` names, LLVM triples, emit outputs, and platform status.
- [Compiler Workflow](https://github.com/anomalyco/blood/blob/dev/docs/compiler-workflow.md) - Guide to hacking on `compiler/`, `std/`, and `pkg/`.
- [Upgrading Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/upgrading.md) - `blood update`, toolchain pins, `UPGRADE.md`, `api-diff.txt`, package updates, and `blood rewrite`.
- [Windows Bootstrap Guide](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md) - Experimental instructions for building and running Blood on Windows.

### Examples & Community Books

- [Official Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Starter programs, EasyRacer structured-concurrency suite, streaming LLM gateway, and everyday backend apps (`todobackend`, `etl`, `webhook-hub`).
- [Blood: The Complete Guide (`blood-book`)](https://github.com/grant-might/blood-book) - Community-written guidebook for learning the Blood programming language.
- [bloodlings](https://github.com/matsilva/bloodlings) - Rustlings-style exercises for Blood, with 117 small exercises in 24 modules and a watch-mode runner.
- [Everyday scripts for beginners](https://github.com/drunk-kraken/everyday-scripts-for-beginners) - Beginner script templates for everyday tasks such as renaming photos, organizing downloads and counting words, checked with Blood 0.0.28.

## First-Party CLI Tools

Zero-unsafe drop-in Unix tools running through Blood's veins in [`apps/`](https://github.com/anomalyco/blood/tree/dev/apps).

- [bawk2](https://github.com/anomalyco/blood/tree/dev/apps/bawk2) - POSIX `awk` interpreter with typed register bytecode and `pkg/regex` ERE matching.
- [bbat](https://github.com/anomalyco/blood/tree/dev/apps/bbat) - Syntax-highlighting `cat` clone with Git change marks.
- [bbench](https://github.com/anomalyco/blood/tree/dev/apps/bbench) - CLI and systems benchmarking tool.
- [bcsv](https://github.com/anomalyco/blood/tree/dev/apps/bcsv) - RFC 4180 CSV/TSV counter, filter, selector, stats, and converter.
- [bdev](https://github.com/anomalyco/blood/tree/dev/apps/bdev) - Repository developer utility for self-hosting verification and checks.
- [bdiff](https://github.com/anomalyco/blood/tree/dev/apps/bdiff) - Diff and unified-patch tool (normal, unified, context, side-by-side, `--apply`).
- [bdu](https://github.com/anomalyco/blood/tree/dev/apps/bdu) - Interactive and scriptable disk usage analyzer.
- [bfd](https://github.com/anomalyco/blood/tree/dev/apps/bfd) - Fast file finder with an `fd`-compatible CLI.
- [bfzf](https://github.com/anomalyco/blood/tree/dev/apps/bfzf) - Non-interactive stdin-to-stdout fuzzy filter.
- [bgrep](https://github.com/anomalyco/blood/tree/dev/apps/bgrep) - Recursive line-oriented searcher with `ripgrep`-compatible output.
- [bhash](https://github.com/anomalyco/blood/tree/dev/apps/bhash) - Streaming BLAKE3 and SHA-256 checksum printer and verifier.
- [bjq](https://github.com/anomalyco/blood/tree/dev/apps/bjq) - `jq`-style JSON filter processor.
- [blood-loc](https://github.com/anomalyco/blood/tree/dev/apps/blood-loc) - Code line counter with language breakdown and JSON output.
- [blood-sd](https://github.com/anomalyco/blood/tree/dev/apps/blood-sd) - Find-and-replace CLI over stdin or files with atomic in-place rename.
- [blood-tools](https://github.com/anomalyco/blood/tree/dev/apps/blood-tools) - Adoption switcher for managing the Blood CLI suite.
- [bmd](https://github.com/anomalyco/blood/tree/dev/apps/bmd) - Markdown renderer for terminal ANSI or semantic HTML5.
- [bpm](https://github.com/anomalyco/blood/tree/dev/apps/bpm) - Process list viewer.
- [bproto](https://github.com/anomalyco/blood/tree/dev/apps/bproto) - Protobuf v3 schema binding generator (`.pb.blood`).
- [bsed](https://github.com/anomalyco/blood/tree/dev/apps/bsed) - POSIX and GNU `sed` stream editor.
- [bsort](https://github.com/anomalyco/blood/tree/dev/apps/bsort) - C-locale text and binary record sorter.
- [bsqlite](https://github.com/anomalyco/blood/tree/dev/apps/bsqlite) - SQL script runner for SQLite `.db` files with WAL support.
- [bterm](https://github.com/anomalyco/blood/tree/dev/apps/bterm) - Standalone interactive terminal application built on `pkg/ui`.
- [btoml](https://github.com/anomalyco/blood/tree/dev/apps/btoml) - Comment-preserving TOML 1.1/1.0 query, edit, and formatter.
- [bwc](https://github.com/anomalyco/blood/tree/dev/apps/bwc) - Streaming `wc` for lines, words, bytes, UTF-8 characters, and max line length.

## First-Party Packages

Batteries included in the bloodstream under [`pkg/`](https://github.com/anomalyco/blood/tree/dev/pkg) — add any of them with `blood pkg add <name>`.

### Data Formats

- [arrow](https://github.com/anomalyco/blood/tree/dev/pkg/arrow) - Apache Arrow arrays, record batches, compute kernels, and IPC files.
- [cbor](https://github.com/anomalyco/blood/tree/dev/pkg/cbor) - Encoding and decoding for CBOR.
- [config](https://github.com/anomalyco/blood/tree/dev/pkg/config) - Settings merged from `.env` and TOML with secrets redacted from errors.
- [csv](https://github.com/anomalyco/blood/tree/dev/pkg/csv) - Reading and writing CSV and TSV.
- [gguf](https://github.com/anomalyco/blood/tree/dev/pkg/gguf) - Model headers, metadata, and tensor tables in the GGUF format.
- [html](https://github.com/anomalyco/blood/tree/dev/pkg/html) - WHATWG HTML decoding, sealed HTML, CSS, JS, and URL types, and context-aware escapers.
- [md](https://github.com/anomalyco/blood/tree/dev/pkg/md) - Markdown and GFM rendering to HTML or terminal text.
- [mermaid](https://github.com/anomalyco/blood/tree/dev/pkg/mermaid) - Diagram layout and SVG export for Mermaid.
- [msgpack](https://github.com/anomalyco/blood/tree/dev/pkg/msgpack) - MessagePack encoding and decoding.
- [parquet](https://github.com/anomalyco/blood/tree/dev/pkg/parquet) - Apache Parquet reader.
- [pdf](https://github.com/anomalyco/blood/tree/dev/pkg/pdf) - Reading, splitting, merging, and raw text extraction for PDF documents.
- [proto](https://github.com/anomalyco/blood/tree/dev/pkg/proto) - Protobuf encoding, decoding, and code generation (`proto.gen`).
- [semver](https://github.com/anomalyco/blood/tree/dev/pkg/semver) - Semantic versions and version requirements.
- [toml](https://github.com/anomalyco/blood/tree/dev/pkg/toml) - Comment-preserving TOML parser, editor, and formatter.
- [xml](https://github.com/anomalyco/blood/tree/dev/pkg/xml) - Streaming XML 1.0 chunk scanner.
- [yaml](https://github.com/anomalyco/blood/tree/dev/pkg/yaml) - Parser and writer for YAML 1.2.2.

### Compression & Archives

Gzip, Deflate, and Zstandard are built right into [`std/compress`](https://github.com/anomalyco/blood/tree/dev/std/compress).

- [brotli](https://github.com/anomalyco/blood/tree/dev/pkg/brotli) - Decoder for Brotli-compressed data.
- [lz4](https://github.com/anomalyco/blood/tree/dev/pkg/lz4) - Blocks and frames for LZ4.
- [snappy](https://github.com/anomalyco/blood/tree/dev/pkg/snappy) - Blocks and frames for Snappy.
- [tar](https://github.com/anomalyco/blood/tree/dev/pkg/tar) - USTAR, PAX, and GNU tar archives.
- [xz](https://github.com/anomalyco/blood/tree/dev/pkg/xz) - Compression with XZ and LZMA2.
- [zip](https://github.com/anomalyco/blood/tree/dev/pkg/zip) - Archive reading and writing for ZIP files.

### Databases

- [bsqlite](https://github.com/anomalyco/blood/tree/dev/pkg/bsqlite) - Pure-Blood SQLite 3 reader and writer with C ABI and WebAssembly support (`bsqlite.cabi`).
- [kv](https://github.com/anomalyco/blood/tree/dev/pkg/kv) - Embedded key-value store.
- [pg](https://github.com/anomalyco/blood/tree/dev/pkg/pg) - PostgreSQL client.
- [Redis](https://github.com/anomalyco/blood/tree/dev/pkg/redis) - Client for Redis.
- [sql](https://github.com/anomalyco/blood/tree/dev/pkg/sql) - Unified strongly-typed SQL interface (`sql`, `sql.sqlite`, `sql.pg`) backed by `bsqlite` or `pg`.

### Networking

- [grpc](https://github.com/anomalyco/blood/tree/dev/pkg/grpc) - Clients and servers for gRPC.
- [http](https://github.com/anomalyco/blood/tree/dev/pkg/http) - HTTP/1.1, HTTP/2, HTTP/3 (`http.h3`), HTTPS (`http.tls`), routing, SSE, WebSockets, and `@derive(http.Api)`.
- [jsonrpc](https://github.com/anomalyco/blood/tree/dev/pkg/jsonrpc) - JSON-RPC 2.0 messages, clients, and servers.
- [jwt](https://github.com/anomalyco/blood/tree/dev/pkg/jwt) - JSON Web Token signing and verification (pre-alpha, unaudited).
- [mcp](https://github.com/anomalyco/blood/tree/dev/pkg/mcp) - Model Context Protocol server core and newline-delimited JSON-RPC stdio transport.
- [quic](https://github.com/anomalyco/blood/tree/dev/pkg/quic) - Transport for QUIC over ngtcp2 and OpenSSL.
- [tls](https://github.com/anomalyco/blood/tree/dev/pkg/tls) - Certificate verification and TLS 1.3 with socket separation (`tls.io`; pre-alpha, unaudited).

### Text & Search

- [ansi](https://github.com/anomalyco/blood/tree/dev/pkg/ansi) - Terminal ANSI escape sequence scanner.
- [diff](https://github.com/anomalyco/blood/tree/dev/pkg/diff) - Diffs, patches, and three-way merges.
- [fuzzy](https://github.com/anomalyco/blood/tree/dev/pkg/fuzzy) - Scored fuzzy matching for interactive pickers.
- [grammar](https://github.com/anomalyco/blood/tree/dev/pkg/grammar) - Constrain LLM output to a JSON Schema, regex, or EBNF grammar.
- [regex](https://github.com/anomalyco/blood/tree/dev/pkg/regex) - Regular expression engine.
- [syntax](https://github.com/anomalyco/blood/tree/dev/pkg/syntax) - Fast syntax-highlighting lexer for ten languages.
- [tree_sitter](https://github.com/anomalyco/blood/tree/dev/pkg/tree_sitter) - Tree-sitter grammar runner with incremental edit support.

### Collections & Numbers

- [bitmap](https://github.com/anomalyco/blood/tree/dev/pkg/bitmap) - Dense and Roaring bitmaps.
- [blas](https://github.com/anomalyco/blood/tree/dev/pkg/blas) - Vector and matrix routines in Blood or via Accelerate and OpenBLAS (`blas.cblas`).
- [cache](https://github.com/anomalyco/blood/tree/dev/pkg/cache) - Bounded caches with LRU or TinyLFU eviction and TTL expiry.
- [decimal](https://github.com/anomalyco/blood/tree/dev/pkg/decimal) - Exact decimal arithmetic for financial calculations.
- [graph](https://github.com/anomalyco/blood/tree/dev/pkg/graph) - Data structures, traversals, and shortest paths.
- [kmeans](https://github.com/anomalyco/blood/tree/dev/pkg/kmeans) - K-means clustering.
- [math](https://github.com/anomalyco/blood/tree/dev/pkg/math) - 2D/3D vectors, matrices, quaternions, and LaTeX math layout (`math.tex`).
- [pool](https://github.com/anomalyco/blood/tree/dev/pkg/pool) - Bounded pools for connections and reusable resources.
- [ratelimit](https://github.com/anomalyco/blood/tree/dev/pkg/ratelimit) - Token-bucket rate limiters.
- [rational](https://github.com/anomalyco/blood/tree/dev/pkg/rational) - Exact rational fractions.
- [schedule](https://github.com/anomalyco/blood/tree/dev/pkg/schedule) - Retry and repeat schedules with jitter.
- [sketch](https://github.com/anomalyco/blood/tree/dev/pkg/sketch) - Probabilistic data structures (Bloom, cuckoo, HyperLogLog, Count-Min, KLL).
- [trie](https://github.com/anomalyco/blood/tree/dev/pkg/trie) - Radix tries and IP routing tables.
- [uint](https://github.com/anomalyco/blood/tree/dev/pkg/uint) - 128-, 256-, and 512-bit unsigned integers.

### Cryptography

> [!WARNING]
> All cryptography and TLS packages in Blood are early pre-alpha and unaudited. Do not use them in production.

- [bls](https://github.com/anomalyco/blood/tree/dev/pkg/bls) - BLS12-381 signatures via `blst`.
- [kzg](https://github.com/anomalyco/blood/tree/dev/pkg/kzg) - Polynomial commitments for KZG via `blst`.
- [merkle](https://github.com/anomalyco/blood/tree/dev/pkg/merkle) - Hash trees and inclusion proofs.
- [secp256k1](https://github.com/anomalyco/blood/tree/dev/pkg/secp256k1) - ECDSA verification and key recovery via `libsecp256k1`.

### Interfaces

- [pty](https://github.com/anomalyco/blood/tree/dev/pkg/pty) - Pseudo-terminal process runner.
- [terminal](https://github.com/anomalyco/blood/tree/dev/pkg/terminal) - Screens, input decoding, and rendering primitives.
- [tui](https://github.com/anomalyco/blood/tree/dev/pkg/tui) - Full-screen and inline terminal UI framework.
- [ui](https://github.com/anomalyco/blood/tree/dev/pkg/ui) - GPU-accelerated native UI framework for macOS, Linux, Windows, iOS, Android, and Web (`ui.web`, `ui.app`, `ui.desktop`, `ui.terminal`).
- [vt](https://github.com/anomalyco/blood/tree/dev/pkg/vt) - Headless virtual terminal emulator.

### Graphics, Audio & Time

- [audio](https://github.com/anomalyco/blood/tree/dev/pkg/audio) - Sound synthesis, musical scores, and built-in effects (`audio.sfx`).
- [color](https://github.com/anomalyco/blood/tree/dev/pkg/color) - Working with color spaces, corrections, and `.cube` LUTs.
- [ffv1](https://github.com/anomalyco/blood/tree/dev/pkg/ffv1) - Lossless video frame encoder and decoder in FFV1.
- [flac](https://github.com/anomalyco/blood/tree/dev/pkg/flac) - Lossless audio reader and writer for FLAC.
- [gpu](https://github.com/anomalyco/blood/tree/dev/pkg/gpu) - Building blocks for GPU hosts with a simulator for deterministic tests.
- [image](https://github.com/anomalyco/blood/tree/dev/pkg/image) - Decoding, resizing, and encoding with C ABI and WebAssembly support (`image.cabi`).
- [materials](https://github.com/anomalyco/blood/tree/dev/pkg/materials) - OpenPBR materials and procedural surfaces.
- [motion](https://github.com/anomalyco/blood/tree/dev/pkg/motion) - Springs, easing curves, and animation sequences.
- [noise](https://github.com/anomalyco/blood/tree/dev/pkg/noise) - Seeded procedural noise generators.
- [shader](https://github.com/anomalyco/blood/tree/dev/pkg/shader) - WGSL fragment shaders that can also run on the CPU.
- [svg](https://github.com/anomalyco/blood/tree/dev/pkg/svg) - Parser and CPU rasterizer for SVG.
- [time](https://github.com/anomalyco/blood/tree/dev/pkg/time) - Database of time zones and conversions.
- [timeline](https://github.com/anomalyco/blood/tree/dev/pkg/timeline) - Frame and shutter timing utilities for video.

### Systems & Testing

- [abi](https://github.com/anomalyco/blood/tree/dev/pkg/abi) - Generate C, Metal, WGSL, and HLSL headers directly from Blood structs.
- [binfmt](https://github.com/anomalyco/blood/tree/dev/pkg/binfmt) - Parsers for ELF, Mach-O, PE, archives, and DWARF line tables.
- [core](https://github.com/anomalyco/blood/tree/dev/pkg/core) - Shared core types (`blood_core`) for assets, snapshots, and caches.
- [Git](https://github.com/anomalyco/blood/tree/dev/pkg/git) - Read local Git repositories (index, objects, refs, history, diffs, and status).
- [jni](https://github.com/anomalyco/blood/tree/dev/pkg/jni) - Java Native Interface bindings.
- [log](https://github.com/anomalyco/blood/tree/dev/pkg/log) - Sinks for `std.Log` including stderr, files, memory, and OpenTelemetry (`log.otlp`).
- [lua](https://github.com/anomalyco/blood/tree/dev/pkg/lua) - Pure-Blood, sandboxed Lua 5.1 interpreter.
- [metrics](https://github.com/anomalyco/blood/tree/dev/pkg/metrics) - Prometheus counters, gauges, and histograms.
- [objc](https://github.com/anomalyco/blood/tree/dev/pkg/objc) - Objective-C interop for Apple platforms.
- [otel](https://github.com/anomalyco/blood/tree/dev/pkg/otel) - OpenTelemetry distributed tracing.
- [verify](https://github.com/anomalyco/blood/tree/dev/pkg/verify) - Property-based testing, exhaustive finite-state model checking, and simulation.
- [walk](https://github.com/anomalyco/blood/tree/dev/pkg/walk) - `.gitignore`-aware directory walker.
- [watch](https://github.com/anomalyco/blood/tree/dev/pkg/watch) - Directory tree filesystem watcher with C ABI support (`watch.cabi`).

## Blood Transfusions

Ports, bold rewrites, and cross-ecosystem bridges — pumping fresh Blood into software from other worlds.

- [bleedability](https://github.com/v2nt/bleedability) - Extracts the main article from an HTML page as Markdown, text, HTML or JSON, ported from Mozilla Readability.
- [Blood Anything](https://github.com/nazeeh111/blood-anything) - CLI that replays the same inputs against the original program and a Blood port to compare output and speed.
- [Blood SEO](https://github.com/ogentoai/bloodseo) - OpenSEO rebuilt as one program, with the same 106 agent tools and data from treg.to.
- [blood-metal](https://github.com/0xZKnw/blood-metal) - Zero-unsafe typed Apple Metal compute bindings for Blood with C ABI, Rust/Python bridges, and GEMV roofline benchmarks.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - End-to-end encrypted short-code peer-to-peer file transfer written in Blood with a lightweight Rust desktop window.
- [bloodbond](https://github.com/irlserver/bloodbond) - SRTLA bonding sender rewritten in Blood as a drop-in replacement for `srtla_send`.
- [Bloodborne](https://github.com/sxnzs/bloodborne) - Terminal coding agent ported from Pi and shipped as one native program.
- [bloodbuzz](https://github.com/jpowersdev/bloodbuzz) - Port of the HarfBuzz OpenType and AAT text shaping engine to Blood, for native and WebAssembly.
- [bloodport](https://github.com/KnightShadows/bloodport) - CLI and MCP server that scaffolds, records, and verifies ports of codebases into Blood.
- [Bloodstat](https://github.com/ogentoai/bloodstat) - One-program alternative to PostHog that works with PostHog's own SDKs and API.
- [blu](https://github.com/cortesi/blu) - An embeddable Luau runtime written in Blood, with a type checker, bytecode compiler and virtual machine.
- [boodle](https://github.com/crqch/boodle) - Terminal client for Moodle ported from Noodle into Blood.
- [bsoup](https://github.com/dallas-ng/bsoup) - Port of Python's Beautiful Soup that parses, searches, edits and prints HTML, even when it is broken.
- [BTaffy](https://github.com/six-tech/BTaffy) - Port of the Taffy CSS layout engine to Blood with Flexbox, Grid, Block, and Float.
- [Crimson](https://github.com/mikketa/Crimson) - Unofficial early-stage port of Minecraft: Java Edition 26.3 to Blood.
- [diff-so-bloody](https://github.com/zero2005x/diff-so-bloody) - Native reimplementation of diff-so-fancy that highlights Git diffs with low memory use.
- [EMA Bleeding](https://github.com/tamerkanak/ema-bleeding) - Turkish text-to-speech model EMA Lightning rewritten to run on the CPU without Python or PyTorch.
- [fast-anything-blood](https://github.com/ChargingTrex/fast-anything-blood) - Agent skill and interleaved benchmarking harness for profiling Blood 0.0.26 workloads and porting CPU-bound hotspots to verified Blood cdylib or wasm32 modules.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) - Firecrawl Local rebuilt in Blood, with scrape, crawl, map, and serve commands.
- [Hemium](https://github.com/explise/hemium) - Appium-compatible mobile automation server for Android and iOS.
- [hemoglob](https://github.com/twigpine/hemoglob) - Glob matcher ported from minimatch and checked against the original.
- [libphonenumber.blood](https://github.com/distortriver/libphonenumber.blood) - Port of Google's libphonenumber to Blood for parsing, validating, and formatting phone numbers.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - Llama.cpp rebuilt in Blood, with Apple Metal and NVIDIA CUDA inference plus OpenAI and Anthropic APIs.
- [marrow](https://github.com/Hona/marrow) - Standalone Minecraft mod loader written in Blood with fast startup, live reload, and headless testing.
- [paint2blood](https://github.com/haalp/paint2blood) - Tool written in Blood that ports pure Python, Go, TypeScript, and Rust functions, checks each against the original, and benchmarks both.
- [pgood](https://github.com/eeeebbbbrrrr/pgood) - Framework and tooling for writing PostgreSQL extensions in Blood.
- [PicoFrame](https://github.com/viktor-silakov/picoframe) - Remote desktop for Apple Silicon Macs, with most of its WebRTC stack ported from TailRemote's C code.
- [PixiBlood](https://github.com/codysumpter-cloud/pixiblood) - Processor-side scene, camera, animation, and picking code from PixiJS 3D, compiled to WebAssembly.
- [transfusion](https://github.com/AfkaraLP/transfusion) - Blood, sweat & Rust: an unofficial interpreter, linker, and WebAssembly compiler that runs public Blood projects.

## Toolchains & Experiments

Languages, REPLs, parsers, and workbenches built to poke at the bloodstream.

- [blood-bench](https://github.com/build-on-blood/blood-bench) - Reproducible, hardware-tagged benchmark harness for Blood with cross-language byte-identical output checks.
- [blood-bindgen](https://github.com/DiegoCraft26/blood-bindgen) - Generate Blood bindings from a C header, and check hand-written ones against it.
- [blood-factory](https://github.com/build-on-blood/blood-factory) - Starter factory that turns capability specs into compile-gated, byte-reproducible Blood artifacts.
- [blood-hearth](https://github.com/OneNoted/blood-hearth) - WebAssembly workbench written in Blood.
- [Blood Oath](https://github.com/komplexkonjugat/blood-oath) - Formal contract verifier and zero-dependency dependent-type proof kernel written in Blood that proves linked BIR functions or produces concrete failing inputs, with a Lean 4 and nanoda certified core.
- [blood-repl](https://github.com/MoviaQ/blood-repl) - Unofficial interactive REPL for the Blood language.
- [blood-shuttle](https://github.com/OneNoted/blood-shuttle) - Grammar toolkit and parser generator written in Blood.
- [blood-spruce](https://github.com/OneNoted/blood-spruce) - Scripting language with a bytecode compiler, stack machine, and diagnostics written in Blood.
- [blood-wasm](https://github.com/build-on-blood/blood-wasm) - WebAssembly target probes, starter templates, and Node.js runtime checks for Blood.
- [bloodos (saboorsarem)](https://github.com/saboorsarem/bloodos) - Experimental operating system with a Blood userspace and a bootable x86-64 kernel.

## Editor & IDE Support

Keep your syntax razor-sharp.

### Official Integrations

- [Editor Support Overview](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - Documentation for official Tree-sitter, TextMate/VS Code, Zed, and Neovim integrations.
- [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Official Tree-sitter grammar and generated C parser mirror for Blood.
- [Neovim Integration](https://github.com/anomalyco/blood/tree/dev/editors/nvim) - Official Neovim filetype detection and `nvim-treesitter` configuration.
- [Sublime Text Integration](https://github.com/anomalyco/blood/tree/dev/editors/sublime) - Official Sublime Text syntax highlighting for `.blood` files.
- [TextMate & VS Code Extension](https://github.com/anomalyco/blood/tree/dev/editors/textmate) - Standalone TextMate grammar and VS Code extension (compatible with Cursor, Windsurf, VSCodium, and Shiki).
- [Zed Extension (Official)](https://github.com/anomalyco/blood/tree/dev/editors/zed) - Official Zed syntax highlighting and language configuration extension.

### Community Editor Tooling

- [blood-lsp](https://github.com/conikeec/blood-lsp) - Hybrid LSP 3.17 language server with VS Code and Zed extensions.
- [blood-theme.el](https://github.com/tirimia/blood-theme.el) - Dark editorial Emacs theme inspired by `blood-lang.org`.
- [blood-ts-mode](https://github.com/GodJeam/blood-ts-mode) - Emacs Tree-sitter major mode, Eglot LSP integration, and CLI workflow for Blood.
- [blood-zed](https://github.com/WillCraig/blood-zed) - Community Zed extension adding syntax highlighting, LSP, tasks, and runnable tests.
- [bloodier](https://github.com/onurceri/bloodier) - Unofficial code formatter, Test Explorer, and VS Code support for Blood.
- [doom-blood](https://github.com/riccardomerolla/doom-blood) - Doom Emacs module with keybindings, language server setup, and environment checks for Blood, built on blood.el.
- [ij-blood](https://github.com/jonnyzzz/ij-blood) - Unofficial Blood language support for IntelliJ-based IDEs.
- [vscode-blood](https://github.com/LegacyCodeHQ/vscode-blood) - VS Code extension for the Blood programming language, with a language server and compiler diagnostics.

## Community Libraries & Frameworks

Fresh plasma from the community.

- [aortix](https://github.com/pichxyaponn/aortix) - Contract-first HTTP framework that generates validation errors, OpenAPI docs, and WebSocket endpoints.
- [Auro-Blood](https://github.com/pdl-clay/auro-blood) - Native desktop framework that pairs an app shell with Blood's GPU UI and view-level hot reload.
- [batatui](https://github.com/orhun/batatui) - Blood library for cooking up terminal user interfaces, ported from Ratatui.
- [bgpu](https://github.com/joseluk/bgpu) - Cross-platform graphics API for Blood, modeled on wgpu, for desktop GPUs and the browser.
- [BLIM](https://github.com/srcoldman/blim) - Image format and codec written in Blood, with Windows and Android apps.
- [Blood Animate](https://github.com/playzae/blood-animate) - Animated UI components, 3D scenes, and shaders shown as compiled Blood WebAssembly and WebGPU.
- [Blood Cell](https://github.com/bloodcell-dev/blood-cell) - Toolkit for building Android apps in Blood, with GPU-drawn widgets and commands to run, sign, and package them.
- [Blood Engine](https://github.com/4cecoder/bloodengine) - Early-stage 3D game engine for Apple silicon Macs, with rollback netcode, physics, cloth, crowds of animated people and a walkable seaside Rio town.
- [Blood Visual](https://github.com/sambhram1/blood-image) - Engine that draws posters, charts, and generative images from Blood scene code.
- [blood-3d](https://github.com/machillef/blood-3d) - Browser game engine that builds a Blood game into one offline HTML file, with replay and MCP scene tools.
- [blood-3d-formats](https://github.com/needle-tools/blood-3d-formats) - Reads, edits, validates, and writes glTF files, with codecs for the formats stored inside them.
- [blood-brotli](https://github.com/arch-fan/blood-brotli) - Brotli encoder with levels 0 to 11, streams, and dictionaries, also usable as a C library.
- [blood-cages](https://github.com/build-on-blood/blood-cages) - Drop-in caps: [] security cages for Blood, exported over the C ABI for Python, Node, Go, and C hosts.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) - Community packages for Blood in one repository that takes pull requests.
- [blood-earcut](https://github.com/lassenordahl/blood-earcut) - Polygon triangulation library, with holes, 3D polygons, and extrusion into meshes.
- [blood-font-raster](https://github.com/adonm/blood-font-raster) - Anti-aliased glyph rasterizer with shaping, glyph caches, and CSS `font-family` matching.
- [blood-i18n](https://github.com/FernandoX7/blood-i18n) - Pure-Blood internationalization library (`caps: []`, zero FFI, 0-import WebAssembly) with 10.5 ns zero-alloc plurals, exact currencies, dates, units, RTL, Unicode MessageFormat 2.0, and XSS-safe HTML.
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - Structured extraction library for Blood agents that validates JSON replies from an OpenAI-compatible model against a schema and retries with the exact validation errors.
- [blood-jsonc](https://github.com/AnonJon/blood-jsonc) - JSONC reader and editor that keeps comments and layout intact.
- [blood-lobby](https://github.com/MiaFate/blood-lobby) - WebSocket lobbies and rooms for multiplayer games, with reconnecting player sessions.
- [blood-mail](https://github.com/simciudev/blood-mail) - Email library with HTML templates, SMTP delivery, 15 provider APIs and an in-memory test outbox.
- [blood-mongo](https://github.com/tedin7/blood-mongo) - MongoDB client and BSON implementation for Blood.
- [blood-mssql](https://github.com/culpritsql/blood-mssql) - Query SQL Server, call stored procedures and bulk-load rows over TDS 8.0.
- [blood-native](https://github.com/erkamyaman/blood-native) - Write iOS and Android apps in Blood with real native views, run and built with Expo.
- [blood-nfd](https://github.com/tedin7/blood-nfd) - Unicode canonical decomposition (NFD) library for Blood.
- [blood-oath](https://github.com/baronunread/blood-oath) - Accounts and sign-in for Blood apps: passwords, sessions and GitHub sign-in in SQLite or PostgreSQL. Early, not for production.
- [blood-raft](https://github.com/AnonJon/blood-raft) - Raft consensus that keeps the same list of entries on several servers.
- [blood-ui-gallery](https://github.com/AlexeyTsvetkov/blood-ui-gallery) - Interactive showcase gallery of Blood's `ui.kit` components.
- [blood-web](https://github.com/adonm/blood-web) - Web engine packages for HTML, CSS, layout, paint, and JavaScript, with an embeddable headless browser.
- [blood-woff](https://github.com/adonm/blood-woff) - WOFF 1.0 and WOFF 2.0 web font decoder.
- [blood-yamux](https://github.com/AnonJon/blood-yamux) - Many streams over one connection, compatible with HashiCorp's yamux.
- [Blood2D](https://github.com/sapatevaibhav/blood2D) - Code-first Android 2D game framework in Blood with Aseprite decoding, sprite batching, SDF text, saves, Vulkan/GLES 3.0 rendering, and AAudio sound.
- [bloodbORM](https://github.com/pabloprx/bloodborm) - Experimental SQLite schema migrations generated from Blood structs.
- [BloodDB](https://github.com/0xkernveil/BloodDB) - Embedded, single-file, versioned database with branches, 3-way merge, and exact SIMD vector search, written in Blood.
- [BloodModel](https://github.com/snkh0111/BloodModel) - Native Blood library for entropy weighting, TOPSIS, and multi-criteria decision making, verified against Python Decimal.
- [bloodmq](https://github.com/t-tiger/bloodmq) - Job queue for Blood on Redis or Valkey that shares queues with BullMQ v6, with a dashboard and an in-memory store for tests.
- [bloodrdp](https://github.com/orkuhh/bloodrdp) - Fast RDP client library written in Blood.
- [BlooDust](https://github.com/Makto94/bloodust) - Web framework for Blood and PostgreSQL with pages, forms, sessions, transactions, and jobs.
- [bloodvh](https://github.com/lassenordahl/bloodvh) - Mesh BVH library for raycasts, mouse picking, closest points, and collision tests.
- [bloody-mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn) - High-throughput CommonMark-to-HTML parser written in Blood (1.6 GB/s single-core).
- [bloodywasm](https://github.com/ilyasakin/bloodywasm) - Pure-Blood WebAssembly 1.0 and WASI Preview 1 runtime with 100% W3C spec conformance, native CLI, C ABI, and Wasm-in-Wasm support.
- [bpe](https://github.com/superintelligenceco/bpe) - Pure-Blood `tiktoken`-compatible BPE tokenizer (`cl100k_base`, `o200k_base`, `r50k_base`) with parallel batch encoding and BPE training (6.5x-14.4x faster than Rust `tiktoken`).
- [bzip](https://github.com/arch-fan/bzip) - Gzip, zlib, and deflate compression and decompression in pure Blood, with streams and threads.
- [dreyri](https://github.com/aoprisan/dreyri) - Experimental framework for live web apps in the style of Elm, run on the server and kept in sync in every open tab.
- [fibrin](https://tangled.org/rockorager.dev/fibrin) - HarfBuzz-compatible OpenType text shaping library written in Blood.
- [Fletch](https://github.com/jonathanperis/fletch) - Native 2D and 3D game engine with a pure core, headless replay, and Metal, Vulkan, and WebAssembly targets.
- [Heme (useCallback)](https://github.com/useCallback/heme) - Machine learning library: tensors and autograd, LLM training and LoRA fine-tuning, CPU inference with an OpenAI-compatible server, safetensors/GGUF/ONNX, tokenizers and DataFrames.
- [hnsw](https://github.com/superintelligenceco/hnsw) - Pure-Blood SIMD-accelerated HNSW approximate nearest-neighbor vector index (`f32x4.fma` + `i8x16.sdot` SQ8, flat arenas, binary persistence).
- [html-sanitizer.blood](https://github.com/distortriver/html-sanitizer.blood) - Allowlist HTML sanitizer that keeps scripts out of user content.
- [ichor](https://github.com/MoonKraken/ichor) - Experimental full-stack web framework written in Blood, modeled after Leptos.
- [ichor (pc-style)](https://github.com/pc-style/ichor) - GPU-accelerated native UI framework for macOS with text editing, lists, menus, and VoiceOver support.
- [Kardio](https://github.com/dzmitrys-dev/kardio) - Pre-alpha web framework with an HTTP server, app scaffolding, code generators and contract checks that suggest patches.
- [linq](https://github.com/dzmitrys-dev/linq-blood-lang) - Pre-alpha query library with C# LINQ-style operators over lists and streams, and a typed SQL builder for SQLite and PostgreSQL.
- [macml-blood](https://github.com/pottekkat/macml-blood) - Library for Apple's on-device text recognition, speech, translation, language analysis, and language model on macOS.
- [marrow (codepawl)](https://github.com/codepawl/marrow) - PyTorch-compatible tensor, autograd, neural network, optimizer, tokenizer, and .pt2 runtime in Blood.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Character-level GPT trainer and sampler in pure, dependency-free Blood.
- [Red UI Kit](https://github.com/swiftflint/reduikit) - Copy-paste UI kit with animated buttons, forms, charts, grids, and page sections drawn with Blood's UI package.
- [SerumUI](https://github.com/rishabhx29/serumui) - Copy-paste UI component library for Blood with 151 components on `pkg/ui` and `ui.kit`, six palettes, 30 shaders, and a live web showcase.
- [simpulse](https://github.com/gernot-ohner/simpulse) - Discrete-event simulation library modelled on Python's SimPy, with its resources, events and interrupts, plus random-number streams, replications and confidence intervals.
- [telegram-bot.blood](https://github.com/distortriver/telegram-bot.blood) - Telegram Bot API library with every method and type, long polling, webhooks, and files.
- [ThreeBlood](https://github.com/ThreeNativeHQ/threeblood) - Port of the Three.js r188 API to Blood on WebGPU, for the browser and native Linux, with full v1 API coverage.
- [twitch.blood](https://github.com/otal-labs/twitch.blood) - Twitch bot library covering the API, EventSub, chat commands, and sign-in.
- [uuid](https://github.com/superintelligenceco/uuid) - Zero-allocation RFC 9562 UUID (v4/v5/v7 + monotonic v7), ULID, and NanoID library for Blood.

## Community Applications & CLI Tools

Real software built in Blood.

- [bcloc](https://github.com/caspiano/blood-cloc) - Counts code, comments and blank lines by language.
- [bleed](https://github.com/anomalyco/bleed) - Browser design tool with layout, photo editing, live shaders, and code on one canvas for people and agents.
- [bleedhix](https://github.com/kulmicas/bleedhix) - Modal terminal editor written in Blood.
- [Blood Impact](https://github.com/arsyadal/blood-impact) - Local MCP server that lists callers and compiler-selected tests before a Blood function changes.
- [Blood Office](https://github.com/saboorsarem/blood-office) - Native desktop office suite with Writer, Calc, and Slides for DOCX, XLSX, PPTX, and PDF.
- [Blood Trail](https://github.com/yan-xbt/bloodtrail) - System cleaner and activity viewer for Windows, Mac, and Linux that shows app memory, connections, and device use.
- [blood-actionlint](https://github.com/yuseferi/blood-actionlint) - Checks GitHub Actions workflow files, a port of actionlint, written in Blood.
- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Headless browser written in Blood, with HTML and Markdown output, screenshots, and Playwright, Puppeteer, Selenium, and MCP interfaces.
- [blood-etch](https://github.com/OneNoted/blood-etch) - Printed circuit board (PCB) design workshop written in Blood.
- [blood-farad](https://github.com/OneNoted/blood-farad) - Analog circuit simulator written in Blood.
- [blood-galley](https://github.com/OneNoted/blood-galley) - Plain-text to PDF typesetter with footnotes, tables, indexes, forms, and booklet printing.
- [blood-groove](https://github.com/OneNoted/blood-groove) - Lossless audio workstation and FLAC inspector written in Blood.
- [blood-hadolint](https://github.com/yuseferi/blood-hadolint) - Dockerfile linter with 51 of hadolint's rules, written in Blood.
- [blood-launcher](https://github.com/davidpdrsn/blood-launcher) - Keyboard launcher for macOS written in Blood.
- [blood-load](https://github.com/yuseferi/blood-load) - HTTP load tester that reports requests per second, latency percentiles, and errors, written in Blood.
- [blood-lychee](https://github.com/yuseferi/blood-lychee) - Finds broken links between files and headings in Markdown, a port of lychee's offline mode, written in Blood.
- [blood-mp](https://github.com/abeb021/blood-mp) - Native media player with a Blood interface and playback through mpv, FFmpeg, and libass.
- [blood-nightjar](https://github.com/OneNoted/blood-nightjar) - Public transport timetable and trip planner written in Blood.
- [blood-nostr-relay](https://github.com/mattn/blood-nostr-relay) - Nostr relay with HTTP, WebSocket, Schnorr verification, and PostgreSQL storage.
- [blood-repocheck](https://github.com/yuseferi/blood-repocheck) - Checks workflows, Dockerfiles and Markdown links of a repository in one run, written in Blood.
- [blood-sandbox](https://github.com/olostep-api/blood-sandbox) - Disposable local Linux VM where coding agents can write code, run tests, and render pages.
- [blood-sound](https://github.com/anomalyco/blood-sound) - Code-first sound studio that synthesizes instruments, effects, and rooms in Blood with no sampled notes.
- [blood-watchexec](https://github.com/yuseferi/blood-watchexec) - Runs a command again whenever files change, a partial port of watchexec, written in Blood.
- [bloodampsuite](https://github.com/ykbytes/bloodampsuite) - Linux guitar amp and effects suite with VST3 and LV2 plugins, pedals, and fret mapping.
- [BloodASR](https://github.com/saddexrnx/bloodasr) - On-device dictation and transcription for Windows, Android, the browser, and recordings.
- [bloodbank](https://github.com/wes/bloodbank) - Package index and docs site for Blood packages crawled from GitHub, with capability badges and API docs, written in Blood.
- [BloodBot](https://github.com/rakazobot/bloodbot) - Native macOS assistant that draws with Metal and connects to a self-hosted Rakazo server.
- [Bloodcast](https://github.com/Facuuurz/bloodcast) - Native command launcher for Windows and Linux, with optional local or cloud AI.
- [Bloodcept](https://github.com/codeceptjs/bloodcept) - JavaScript test runner with Blood Browser included.
- [Bloodclack](https://github.com/vikas5914/bloodclack) - Mechanical keyboard sounds for every keystroke on macOS.
- [BloodClock](https://github.com/Spe1977/BloodClock) - Gothic world clock for Linux with digital and Roman faces, Vulkan fire, and stone-crypt audio.
- [blooddesk](https://github.com/Dafenxz0/blooddesk) - Remote desktop app with a small native binary, a unified relay server, and a browser viewer.
- [blooddocs](https://github.com/vajbratya/blooddocs) - Collaborative document editor for people and models, with CRDT sync and tracked suggestions.
- [bloodkit](https://github.com/ilyasakin/bloodkit) - Sandboxed virtual Bash shell and in-memory VFS in pure Blood with GNU parity, native CLI, C ABI, and zero-import WebAssembly.
- [Bloodlathe](https://github.com/Sstobo/bloodlathe) - Pipeline that turns pictures into 3D characters, creatures, and props with skeletons and procedural animation.
- [Bloodload](https://github.com/jangkau-solusi-digital/bloodload) - HTTP load tester for the terminal and CI that can fail a job when latency or errors exceed a budget.
- [BloodLoss](https://github.com/LevitateOS/bloodloss) - Tools of a Linux distribution where your own AI agent looks after the system, and a change that breaks it has a way back.
- [bloodmark](https://github.com/adetxt/bloodmark) - Native Mac notes app for folders of Markdown files, including Obsidian vaults.
- [BloodMesh](https://github.com/saahiyo/BloodMesh) - Reconstructs photos one shape at a time in the browser using a Blood search engine compiled to WebAssembly.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - HTML to video engine written in Blood that renders pages without a browser.
- [bloodql](https://github.com/UrosNikolic/bloodql) - Database GUI for PostgreSQL, MySQL, SQLite, and ClickHouse on macOS and Linux, written in Blood.
- [bloodr](https://github.com/oneforall001/bloodr) - Terminal multiplexer that keeps shells alive so you can detach and return to the same workspace.
- [BloodRAG](https://github.com/KnightShadows/BloodRAG) - Local code and docs retrieval MCP server with web extraction and no external vector database.
- [bloodread](https://github.com/iam-saiteja/Blood-Read) - Document converter that turns PDF, Office, EPUB, HTML, and CSV files into Markdown or a JSON AST.
- [Bloodroid Studio](https://github.com/mohakchakraborty2004/bloodroid-studio) - Desktop IDE for Android with a sandboxed interface and a native Blood backend.
- [bloodshot](https://github.com/anomalyco/bloodshot) - Code-first film studio written in Blood, combining 3D modeling, path tracing, simulation, motion graphics, compositing, editing, and sound mixing.
- [BloodTray](https://github.com/PranshuBasak/BloodTray) - Windows tray app with 103 small tools for images, video, audio, text, the screen and the phone, rewritten from QUANT.
- [BloodVault](https://github.com/devmodee/bloodvault) - Native Windows app for Markdown notes that opens Obsidian vaults with backlinks, tags, and search.
- [bloodver](https://github.com/wezter96/bloodver) - Native SemVer release checker written in Blood.
- [BloodVoice](https://github.com/vk-maurya/bloodvoice) - On-device Android dictation that writes speech into the focused field through an accessibility overlay.
- [Bloodwork](https://github.com/needle-tools/bloodwork) - Native Mac app that maps Git repositories by disk use, dependencies, and coding-agent activity.
- [bloodyfiles](https://github.com/yearsofabuse/bloodyfiles) - Small native file explorer for Windows 11 with tabs, search, and a preview pane.
- [Bloodym](https://github.com/gusquadri/bloodym) - Native YouTube Music player for Mac and Linux with a desktop window, a terminal interface, and its own audio engine.
- [bloodytube](https://github.com/harshabuddala/bloodytube) - YouTube and YouTube Music app for Mac, Android, and Linux.
- [bnuc](https://github.com/sumant1122/bnuc) - Linux micro-VM container engine for Apple Silicon Macs, aimed at isolated local and agent workloads.
- [Brother Crimson](https://github.com/hoyle95/brother-crimson) - Small playable singing-monk synthesizer for Windows, Mac, and Linux.
- [chord](https://github.com/IKatsuba/chord) - Terminal that runs Claude Code, Codex, Gemini CLI, and other coding agents side by side or as a team.
- [chvein](https://github.com/Aryainguz/chvein) - Log gateway that receives OpenTelemetry logs or log files, masks secrets, and writes them to ClickHouse.
- [claret](https://github.com/TylerJNewman/claret) - Keyboard launcher for macOS that opens and switches between apps, finds files without Spotlight and tiles windows, written in Blood with an AppKit layer in Objective-C.
- [clot](https://github.com/isthisben/clot) - Native macOS screen recorder and MCP server written in Blood and Objective-C.
- [CodeRed](https://github.com/quanliew28/codered) - Native code editor for macOS and Linux that follows Visual Studio Code's workflow without Electron.
- [cohere-transcribe.blood](https://github.com/tristan-mcinnis/cohere-transcribe.blood) - Offline multilingual speech-to-text engine for Cohere Transcribe 2.0 Nano on Apple Silicon.
- [curdle](https://github.com/RefuseOdd/curdle) - Release obfuscator and LLVM IR bytecode VM for Blood that hides private names, strings, control flow, and source paths without editing original `.blood` files.
- [darq-twin](https://github.com/dark-builders/darq-twin) - Model checker that explores every order of events in a planned program and reports broken promises.
- [Dash](https://github.com/himanchau/blood-thing) - Desktop that turns a Spotify Car Thing into a second screen for OpenCode, Codex, and Claude Code.
- [Drip](https://github.com/kriai/drip) - Push-to-talk dictation for macOS that types what you say at the cursor, with speech recognition on the Mac itself.
- [drip (jondot)](https://github.com/jondot/dripsynth) - Synthesizer with FM, analog, wavetable, and mono engines, plus drums, a groove box, and plugin formats.
- [eda](https://github.com/ashaney/eda) - Miller-columns terminal file manager written in Blood.
- [Elmofire](https://github.com/ryuzcorp/elmofire) - Headless platform that runs workers, durable objects, SQLite, KV, R2, and static assets.
- [faceblood](https://github.com/wantedvikas/faceblood) - Browser tool that pulls a 3D head so the face in a photo follows, with no upload.
- [FaceTidy](https://github.com/adb-lab/facetidy) - Sort photos and videos into one folder per person on Windows, offline.
- [Femme](https://github.com/kouzen-neo/femme-ai-blood) - Live2D desktop companion for Linux and Android that chats, remembers you, and lip-syncs.
- [FlashFind](https://github.com/swiftflint/flashfind) - Instant search for files, folders, apps, and settings on Windows.
- [Gambit](https://github.com/gambit-agent/Gambit) - Terminal coding agent that works with many models, teams of agents, and undo that includes files.
- [gyrase](https://github.com/zaydiscold/gyrase) - Multi-core and GPU-accelerated Smith-Waterman DNA/protein sequence search and alignment tool for macOS, written in Blood.
- [hemadoc](https://github.com/rbobillot/hemadoc) - Drop-in documentation site generator with themes and source-linked snippets, written in Blood.
- [hemodock](https://github.com/AnonJon/hemodock) - Small native Docker app for macOS that comes with its own Linux engine.
- [hemoglyph](https://github.com/Abaans/hemoglyph) - Icon maker for macOS and the command line, written in Blood, that draws matching, animated icons from short text recipes and exports SVG, PNG and Lottie.
- [hemogram](https://github.com/AmanoTeam/hemogram) - Experimental Telegram MTProto client written in Blood.
- [hird](https://github.com/aoprisan/hird/tree/main/blood) - Experimental shared task queue and memory for coding agents, with a CLI, terminal and web boards, and MCP and HTTP servers, reimplemented in Blood from the Rust original.
- [hookvein](https://github.com/doable-team/hookvein) - Webhook relay that gives localhost a public URL and keeps requests on your machine for inspection and replay.
- [LeakCheck](https://github.com/build-on-blood/bloodline) - Scans a document for secrets before it goes out, reporting line, kind, and column — never the secret itself.
- [leech](https://github.com/cyriltovena/leech) - Native disk explorer written in Blood that finds large files, reviews worktrees, and clears build caches.
- [liquid-blood](https://github.com/Abaans/liquid-blood) - Native liquid glass renderer for macOS and Linux, written in Blood, that bends and lights what is behind a shape, with a command line tool and an MCP server.
- [Littmann](https://github.com/nguyen-ta-cuong/littmann) - Mac app and command-line tool that shows what makes an iOS app large and what can safely be removed.
- [mpack_blood](https://github.com/samrudha01codespace/mpack_blood) - Command-line tool that inspects AI model packages and compresses tensors into `.mp` archives.
- [napkin-canvas](https://github.com/rassul-red/napkin-canvas) - Mac app that shows coding-agent designs on one live board, written in Blood with no browser inside.
- [odst](https://github.com/jackbisceglia/odst) - Lightweight multi-harness orchestration tool written in Blood.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Reads, edits and fills PDFs from the command line or Python: Markdown with tables, CSV and JSON, merge, split, rotate, images and forms.
- [rhumb-tiler](https://github.com/swork1/rhumb-tiler) - Fast vector tile builder written in Blood.
- [runut](https://github.com/satyakwok/runut) - Finds failed requests in JSON and logfmt logs and groups them by the first problem seen.
- [sangria](https://github.com/Nsttt/sangria) - PDF renderer with its own parser, fonts, image codecs, and rasterizer.
- [smear](https://github.com/alecharmon/smear) - Audio and video toolkit for macOS and Linux with an FFmpeg-compatible command line.
- [solidblood](https://github.com/wantedvikas/solidblood) - Browser 3D studio for modeling, animation, and interactions, with a small web player.
- [Switchblade](https://github.com/anomalyco/switchblade) - Native keyboard launcher for macOS, Windows, and Linux that opens apps, finds files, and searches the clipboard.
- [systole](https://github.com/GabrielCoelhoCruz/systole) - Native macOS player for Spotify, Audius and local files, with timed lyrics and a menu bar player, written in Blood.
- [tinyasr-blood-ffi](https://github.com/vishn9893/tinyasr-blood-ffi) - Linux command-line tool that sends a 16 kHz WAV file to TinyASR and prints the transcript.
- [Transfuse](https://github.com/s-kris/transfuse) - Desktop API client for Mac, Windows, and Linux that imports Postman, Bruno, and OpenAPI collections.
- [undermind](https://github.com/eznix86/undermind) - Process manager that runs a Procfile and cron jobs from one binary, written in Blood.
- [vixen](https://github.com/adonm/vixen) - Multi-process web browser written in Blood on top of `blood-web`.

## Games & Demos

Playful experiments, fluid sims, and literal drops of blood for mines.

- [blood-brain](https://github.com/Kedhareswer/blood-brain) - Knowledge graph drawn as a brain, with a WebAssembly question answerer ported from JavaScript that runs in the browser.
- [blood-tests](https://github.com/jakedowns/blood-tests) - Small Blood demos including a WebAssembly `bad-apple-liquid` fluid simulation.
- [blooddoom](https://github.com/ilyasakin/blooddoom) - DOOM .wad engine from scratch in pure Blood targeting native ANSI terminals and 294 KB zero-import WebAssembly.
- [bloodsweeper](https://github.com/luiscleto/bloodsweeper) - Minesweeper with a no-guess assist and drops of blood for mines, written entirely in Blood (UI included).
- [playdate-blood](https://github.com/kubukoz/playdate-blood) - Bloodstream, a Playdate handheld game written in Blood.

## Stories & Field Notes

Deep dives, benchmark write-ups, security audits, and pre-alpha war stories. Wrote a blog post, migration diary, or "I rewrote X in Blood at 2 AM" tale? Drop your blood!

- [Anomaly Radar](https://github.com/minpeter/anomaly-radar) - Independent field archive tracking releases, films, and builders across Anomaly and OpenCode.
- [Security & Ownership Gaps](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md) - Honest breakdown of what Blood's ownership checker currently protects and where the known pre-alpha gaps are.
- [TLS & Crypto Audit Onboarding](https://github.com/anomalyco/blood/blob/dev/pkg/tls/tls-audit-onboarding.md) - Technical walkthrough for security researchers reviewing `pkg/tls` and `std.crypto`.
- [WebAssembly Size & Speed Notes](https://github.com/anomalyco/blood/blob/dev/bench/wasm/README.md) - Benchmark report comparing Blood and Rust WebAssembly modules (25%–27% smaller gzipped).

## Community & Ecosystem

Find fellow donors, builders, and bug hunters.

- [Anomaly on GitHub](https://github.com/anomalyco) - Organization behind Blood, OpenCode, Rune, Thorn, and Tear.
- [Blood Issue Tracker](https://github.com/anomalyco/blood/issues) - Official bug reports, language proposals, and roadmap discussions.
- [Blood Watch](https://blood-watch.kit-langton.workers.dev) - Hourly ecosystem tracker for public Blood repositories on GitHub.
- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates, and a hermetic builder for the Blood programming language.
- [blood-skills](https://github.com/build-on-blood/blood-skills) - Coding-agent skills for writing, gating, and verifying Blood projects.
- [blood.nix](https://github.com/sakompella/blood.nix) - Nix packaging for Blood and `buildBloodPackage` for Blood projects.
- [setup-blood](https://github.com/acifani/setup-blood) - GitHub Action that installs the Blood programming language in CI.

## Drop Your Blood

Built a package? Pulled off a wild **Blood Transfusion** (port/rewrite)? Shipped a benchmark or survived a pre-alpha war story?

**Drop your blood** by opening a pull request — check the [donor screening guide](CONTRIBUTING.md) first so your donation clears smoothly.

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
