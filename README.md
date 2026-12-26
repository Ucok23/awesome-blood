# Awesome Blood 🩸 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated blood bank of resources, libraries, tools, transfusions, stories, and projects for [**Blood**](https://blood-lang.org) — Anomaly's *"stupidly fast language for building anything."*

Zero `unsafe`. No garbage collector. No lifetime gymnastics. Typed effects (`needs` / `fails`), structured concurrency, built-in model checking, millisecond incremental checks, and enough batteries to power a whole lab.

> [!NOTE]
> Blood is early pre-alpha and evolves fast with no backward compatibility guarantees before 1.0. This list tracks the [Anomaly Blood](https://github.com/anomalyco/blood) language ecosystem (not unrelated projects sharing the name).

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

Straight from the source at [Anomaly](https://github.com/anomalyco).

- [blood-lang.org](https://blood-lang.org) - Official website for the Blood programming language.
- [anomalyco/blood](https://github.com/anomalyco/blood) - Official self-hosting compiler, standard library, first-party packages, and CLI tools.
- [anomalyco/blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible, zero-unsafe Blood benchmarks against Rust, C, C++, Go, Zig, and Rattle.
- [anomalyco/bpack](https://github.com/anomalyco/bpack) - Build Linux OCI images from Dockerfiles in Blood without Docker, BuildKit, or a daemon.
- [anomalyco/casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS, written in Blood.
- [anomalyco/homebrew-tap](https://github.com/anomalyco/homebrew-tap) - Official Homebrew tap for installing Anomaly tools including `blood-tools`.
- [anomalyco/thorn](https://github.com/anomalyco/thorn) - Package manager and build system with JavaScript recipes, written in Blood.
- [anomalyco/thorn-packages](https://github.com/anomalyco/thorn-packages) - Default package registry for Thorn.
- [Blood Coding Agent Skill](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) - Concise language reference and workflow instructions built for AI coding agents.

## Documentation & Learning

Know your blood type before you ship.

### Official Guides & Reference Cards

Built directly into the `blood` CLI (`blood guide <topic>`) and readable online:

- [Blood Guides Index](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Overview of all built-in offline reference cards (`language`, `ownership`, `effects`, `bytes`, `packages`, `concurrency`, `testing`, `ui`, `perf`, `ffi`, `style`, `naming`, `traps`).
- [Language Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/language.md) - Syntax, types, structs, enums, pattern matching, traits, generics, loops, closures, and visibility.
- [Ownership Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ownership.md) - Borrows, `mut`/`move` at call sites, linear types, views, and the clone ladder.
- [Effects Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md) - Typed effects (`needs`/`fails`/`provide`), `try`/`catch`, `?`/`??`, `defer`/`errdefer`, and diagnostics.
- [Concurrency Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/concurrency.md) - `Tasks`, `PoolTasks`, scoped parallelism, channels, `Mutex`, atomics, and cancellation.
- [Testing & Verification Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/testing.md) - `test` blocks, `MemFs`, deterministic simulation, property testing, and `pkg/verify` model checking.
- [UI & TUI Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ui.md) - Building native GPU-rendered desktop/mobile/web UIs with `pkg/ui` and terminal apps with `pkg/tui`.
- [Performance Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/perf.md) - Profiling, benchmarking, `@budget`, `@overflow`, SIMD, and avoiding hidden clones.
- [FFI & WebAssembly Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ffi.md) - C interop, `extern service`, `@export`, `abi.C`, library builds, and WebAssembly targets.
- [Ownership Specification](https://github.com/anomalyco/blood/blob/dev/docs/features/ownership-spec.md) - The sixteen ownership rules with accepted and rejected example programs.
- [Blood Style Guide](https://github.com/anomalyco/blood/blob/dev/docs/blood-style.md) - House style for packages, visibility, tests, build DSLs, and linting.
- [Blood Lexicon](https://github.com/anomalyco/blood/blob/dev/docs/lexicon.md) - Canonical naming conventions and folder layout guidelines.
- [Blood Defaults](https://github.com/anomalyco/blood/blob/dev/docs/blood-defaults.md) - Runtime and standard library defaults, trade-offs, and how to override them.
- [Compiler Workflow](https://github.com/anomalyco/blood/blob/dev/docs/compiler-workflow.md) - Guide to hacking on `compiler/`, `std/`, and `pkg/`.
- [Windows Bootstrap Guide](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md) - Experimental instructions for building and running Blood on Windows.

### Examples & Community Books

- [Official Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Starter programs, EasyRacer structured-concurrency suite, streaming LLM gateway, and everyday backend apps (`todobackend`, `etl`, `webhook-hub`).
- [Blood: The Complete Guide (`blood-book`)](https://github.com/grant-might/blood-book) - Community-written guidebook for learning the Blood programming language.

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
- [cbor](https://github.com/anomalyco/blood/tree/dev/pkg/cbor) - CBOR encoding and decoding.
- [config](https://github.com/anomalyco/blood/tree/dev/pkg/config) - Settings merged from `.env` and TOML with secrets redacted from errors.
- [csv](https://github.com/anomalyco/blood/tree/dev/pkg/csv) - CSV and TSV reading and writing.
- [gguf](https://github.com/anomalyco/blood/tree/dev/pkg/gguf) - GGUF model headers, metadata, and tensor tables.
- [md](https://github.com/anomalyco/blood/tree/dev/pkg/md) - Markdown and GFM rendering to HTML or terminal text.
- [mermaid](https://github.com/anomalyco/blood/tree/dev/pkg/mermaid) - Mermaid diagram layout and SVG export.
- [msgpack](https://github.com/anomalyco/blood/tree/dev/pkg/msgpack) - MessagePack encoding and decoding.
- [parquet](https://github.com/anomalyco/blood/tree/dev/pkg/parquet) - Apache Parquet reader.
- [pdf](https://github.com/anomalyco/blood/tree/dev/pkg/pdf) - PDF reading, splitting, merging, and raw text extraction.
- [proto](https://github.com/anomalyco/blood/tree/dev/pkg/proto) - Protobuf encoding, decoding, and code generation (`proto.gen`).
- [semver](https://github.com/anomalyco/blood/tree/dev/pkg/semver) - Semantic versions and version requirements.
- [toml](https://github.com/anomalyco/blood/tree/dev/pkg/toml) - Comment-preserving TOML parser, editor, and formatter.
- [xml](https://github.com/anomalyco/blood/tree/dev/pkg/xml) - Streaming XML 1.0 chunk scanner.
- [yaml](https://github.com/anomalyco/blood/tree/dev/pkg/yaml) - YAML 1.2.2 parser and writer.

### Compression & Archives

Gzip, Deflate, and Zstandard are built right into [`std/compress`](https://github.com/anomalyco/blood/tree/dev/std/compress).

- [brotli](https://github.com/anomalyco/blood/tree/dev/pkg/brotli) - Brotli decoder.
- [lz4](https://github.com/anomalyco/blood/tree/dev/pkg/lz4) - LZ4 blocks and frames.
- [snappy](https://github.com/anomalyco/blood/tree/dev/pkg/snappy) - Snappy blocks and frames.
- [tar](https://github.com/anomalyco/blood/tree/dev/pkg/tar) - USTAR, PAX, and GNU tar archives.
- [xz](https://github.com/anomalyco/blood/tree/dev/pkg/xz) - XZ and LZMA2 compression.
- [zip](https://github.com/anomalyco/blood/tree/dev/pkg/zip) - ZIP archive reading and writing.

### Databases

- [bsqlite](https://github.com/anomalyco/blood/tree/dev/pkg/bsqlite) - Pure-Blood SQLite 3 reader and writer with C ABI and WebAssembly support (`bsqlite.cabi`).
- [kv](https://github.com/anomalyco/blood/tree/dev/pkg/kv) - Embedded key-value store.
- [pg](https://github.com/anomalyco/blood/tree/dev/pkg/pg) - PostgreSQL client.
- [redis](https://github.com/anomalyco/blood/tree/dev/pkg/redis) - Redis client.
- [sql](https://github.com/anomalyco/blood/tree/dev/pkg/sql) - Unified strongly-typed SQL interface (`sql`, `sql.sqlite`, `sql.pg`) backed by `bsqlite` or `pg`.

### Networking

- [grpc](https://github.com/anomalyco/blood/tree/dev/pkg/grpc) - gRPC clients and servers.
- [http](https://github.com/anomalyco/blood/tree/dev/pkg/http) - HTTP/1.1, HTTP/2, HTTP/3 (`http.h3`), HTTPS (`http.tls`), routing, SSE, WebSockets, and `@derive(http.Api)`.
- [jsonrpc](https://github.com/anomalyco/blood/tree/dev/pkg/jsonrpc) - JSON-RPC 2.0 messages, clients, and servers.
- [jwt](https://github.com/anomalyco/blood/tree/dev/pkg/jwt) - JSON Web Token signing and verification (pre-alpha, unaudited).
- [quic](https://github.com/anomalyco/blood/tree/dev/pkg/quic) - QUIC transport over ngtcp2 and OpenSSL.
- [tls](https://github.com/anomalyco/blood/tree/dev/pkg/tls) - TLS 1.3 and certificate verification with socket separation (`tls.io`; pre-alpha, unaudited).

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
- [graph](https://github.com/anomalyco/blood/tree/dev/pkg/graph) - Graph data structures, traversals, and shortest paths.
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
- [kzg](https://github.com/anomalyco/blood/tree/dev/pkg/kzg) - KZG polynomial commitments via `blst`.
- [merkle](https://github.com/anomalyco/blood/tree/dev/pkg/merkle) - Merkle trees and inclusion proofs.
- [secp256k1](https://github.com/anomalyco/blood/tree/dev/pkg/secp256k1) - ECDSA verification and key recovery via `libsecp256k1`.

### Interfaces

- [pty](https://github.com/anomalyco/blood/tree/dev/pkg/pty) - Pseudo-terminal process runner.
- [terminal](https://github.com/anomalyco/blood/tree/dev/pkg/terminal) - Terminal screens, input decoding, and rendering primitives.
- [tui](https://github.com/anomalyco/blood/tree/dev/pkg/tui) - Full-screen and inline terminal UI framework.
- [ui](https://github.com/anomalyco/blood/tree/dev/pkg/ui) - GPU-accelerated native UI framework for macOS, Linux, Windows, iOS, Android, and Web (`ui.web`, `ui.app`, `ui.desktop`, `ui.terminal`).
- [vt](https://github.com/anomalyco/blood/tree/dev/pkg/vt) - Headless virtual terminal emulator.

### Graphics, Audio & Time

- [audio](https://github.com/anomalyco/blood/tree/dev/pkg/audio) - Sound synthesis, musical scores, and built-in effects (`audio.sfx`).
- [color](https://github.com/anomalyco/blood/tree/dev/pkg/color) - Color spaces, color corrections, and `.cube` LUTs.
- [ffv1](https://github.com/anomalyco/blood/tree/dev/pkg/ffv1) - FFV1 lossless video frame encoder and decoder.
- [flac](https://github.com/anomalyco/blood/tree/dev/pkg/flac) - FLAC lossless audio reader and writer.
- [gpu](https://github.com/anomalyco/blood/tree/dev/pkg/gpu) - Building blocks for GPU hosts with a simulator for deterministic tests.
- [image](https://github.com/anomalyco/blood/tree/dev/pkg/image) - Image decoding, resizing, and encoding with C ABI and WebAssembly support (`image.cabi`).
- [materials](https://github.com/anomalyco/blood/tree/dev/pkg/materials) - OpenPBR materials and procedural surfaces.
- [motion](https://github.com/anomalyco/blood/tree/dev/pkg/motion) - Springs, easing curves, and animation sequences.
- [noise](https://github.com/anomalyco/blood/tree/dev/pkg/noise) - Seeded procedural noise generators.
- [shader](https://github.com/anomalyco/blood/tree/dev/pkg/shader) - WGSL fragment shaders that can also run on the CPU.
- [svg](https://github.com/anomalyco/blood/tree/dev/pkg/svg) - SVG parser and CPU rasterizer.
- [time](https://github.com/anomalyco/blood/tree/dev/pkg/time) - Time zone database and conversions.
- [timeline](https://github.com/anomalyco/blood/tree/dev/pkg/timeline) - Frame and shutter timing utilities for video.

### Systems & Testing

- [abi](https://github.com/anomalyco/blood/tree/dev/pkg/abi) - Generate C, Metal, WGSL, and HLSL headers directly from Blood structs.
- [binfmt](https://github.com/anomalyco/blood/tree/dev/pkg/binfmt) - Parsers for ELF, Mach-O, PE, archives, and DWARF line tables.
- [core](https://github.com/anomalyco/blood/tree/dev/pkg/core) - Shared core types (`blood_core`) for assets, snapshots, and caches.
- [git](https://github.com/anomalyco/blood/tree/dev/pkg/git) - Read local Git repositories (index, objects, refs, history, diffs, and status).
- [jni](https://github.com/anomalyco/blood/tree/dev/pkg/jni) - Java Native Interface bindings.
- [log](https://github.com/anomalyco/blood/tree/dev/pkg/log) - Sinks for `std.Log` including stderr, files, memory, and OpenTelemetry (`log.otlp`).
- [metrics](https://github.com/anomalyco/blood/tree/dev/pkg/metrics) - Prometheus counters, gauges, and histograms.
- [objc](https://github.com/anomalyco/blood/tree/dev/pkg/objc) - Objective-C interop for Apple platforms.
- [otel](https://github.com/anomalyco/blood/tree/dev/pkg/otel) - OpenTelemetry distributed tracing.
- [verify](https://github.com/anomalyco/blood/tree/dev/pkg/verify) - Property-based testing, exhaustive finite-state model checking, and simulation.
- [walk](https://github.com/anomalyco/blood/tree/dev/pkg/walk) - `.gitignore`-aware directory walker.
- [watch](https://github.com/anomalyco/blood/tree/dev/pkg/watch) - Directory tree filesystem watcher with C ABI support (`watch.cabi`).

## Blood Transfusions

Ports, bold rewrites, and cross-ecosystem bridges — pumping fresh Blood into software from other worlds.

- [blood-metal](https://github.com/0xZKnw/blood-metal) - Zero-unsafe typed Apple Metal compute bindings for Blood with C ABI, Rust/Python bridges, and GEMV roofline benchmarks.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - End-to-end encrypted short-code peer-to-peer file transfer written in Blood with a lightweight Rust desktop window.
- [bloodbond](https://github.com/irlserver/bloodbond) - SRTLA bonding sender rewritten in Blood as a drop-in replacement for `srtla_send`.
- [bloodbuzz](https://github.com/jpowersdev/bloodbuzz) - Port of the HarfBuzz OpenType and AAT text shaping engine to Blood, for native and WebAssembly.
- [boodle](https://github.com/crqch/boodle) - Terminal client for Moodle ported from Noodle into Blood.
- [BTaffy](https://github.com/six-tech/BTaffy) - Port of the Taffy CSS layout engine to Blood with Flexbox, Grid, Block, and Float.
- [Crimson](https://github.com/mikketa/Crimson) - Unofficial early-stage port of Minecraft: Java Edition 26.3 to Blood.
- [marrow](https://github.com/Hona/marrow) - Standalone Minecraft mod loader written in Blood with fast startup, live reload, and headless testing.
- [pgood](https://github.com/eeeebbbbrrrr/pgood) - Framework and tooling for writing PostgreSQL extensions in Blood.
- [transfusion](https://github.com/AfkaraLP/transfusion) - Blood, sweat & Rust: an unofficial interpreter, linker, and WebAssembly compiler that runs public Blood projects.

## Toolchains & Experiments

Languages, REPLs, parsers, and workbenches built to poke at the bloodstream.

- [blood-hearth](https://github.com/OneNoted/blood-hearth) - WebAssembly workbench written in Blood.
- [blood-repl](https://github.com/MoviaQ/blood-repl) - Unofficial interactive REPL for the Blood language.
- [blood-shuttle](https://github.com/OneNoted/blood-shuttle) - Grammar toolkit and parser generator written in Blood.
- [blood-spruce](https://github.com/OneNoted/blood-spruce) - Scripting language with a bytecode compiler, stack machine, and diagnostics written in Blood.

## Editor & IDE Support

Keep your syntax razor-sharp.

### Official Integrations

- [Editor Support Overview](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - Documentation for official Tree-sitter, TextMate/VS Code, Zed, and Neovim integrations.
- [anomalyco/tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Official Tree-sitter grammar and generated C parser mirror for Blood.
- [Neovim Integration](https://github.com/anomalyco/blood/tree/dev/editors/nvim) - Official Neovim filetype detection and `nvim-treesitter` configuration.
- [TextMate & VS Code Extension](https://github.com/anomalyco/blood/tree/dev/editors/textmate) - Standalone TextMate grammar and VS Code extension (compatible with Cursor, Windsurf, VSCodium, and Shiki).
- [Zed Extension (Official)](https://github.com/anomalyco/blood/tree/dev/editors/zed) - Official Zed syntax highlighting and language configuration extension.

### Community Editor Tooling

- [blood-lsp](https://github.com/conikeec/blood-lsp) - Hybrid LSP 3.17 language server with VS Code and Zed extensions.
- [blood-theme.el](https://github.com/tirimia/blood-theme.el) - Dark editorial Emacs theme inspired by `blood-lang.org`.
- [blood-ts-mode](https://github.com/GodJeam/blood-ts-mode) - Emacs Tree-sitter major mode, Eglot LSP integration, and CLI workflow for Blood.
- [blood-zed](https://github.com/WillCraig/blood-zed) - Community Zed extension adding syntax highlighting, LSP, tasks, and runnable tests.
- [bloodier](https://github.com/onurceri/bloodier) - Unofficial code formatter, Test Explorer, and VS Code support for Blood.

## Community Libraries & Frameworks

Fresh plasma from the community.

- [blood-font-raster](https://github.com/adonm/blood-font-raster) - Anti-aliased glyph rasterizer with shaping, glyph caches, and CSS `font-family` matching.
- [blood-mongo](https://github.com/tedin7/blood-mongo) - MongoDB client and BSON implementation for Blood.
- [blood-nfd](https://github.com/tedin7/blood-nfd) - Unicode canonical decomposition (NFD) library for Blood.
- [blood-ui-gallery](https://github.com/AlexeyTsvetkov/blood-ui-gallery) - Interactive showcase gallery of Blood's `ui.kit` components.
- [blood-web](https://github.com/adonm/blood-web) - Web engine packages for HTML, CSS, layout, paint, and JavaScript, with an embeddable headless browser.
- [blood-woff](https://github.com/adonm/blood-woff) - WOFF 1.0 and WOFF 2.0 web font decoder.
- [bloodrdp](https://github.com/orkuhh/bloodrdp) - Fast RDP client library written in Blood.
- [bloody-mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn) - High-throughput CommonMark-to-HTML parser written in Blood (1.6 GB/s single-core).
- [bpe](https://github.com/superintelligenceco/bpe) - Pure-Blood `tiktoken`-compatible BPE tokenizer (`cl100k_base`, `o200k_base`, `r50k_base`) with parallel batch encoding and BPE training (6.5x-14.4x faster than Rust `tiktoken`).
- [fibrin](https://tangled.org/rockorager.dev/fibrin) - HarfBuzz-compatible OpenType text shaping library written in Blood.
- [hnsw](https://github.com/superintelligenceco/hnsw) - Pure-Blood SIMD-accelerated HNSW approximate nearest-neighbor vector index (`f32x4.fma` + `i8x16.sdot` SQ8, flat arenas, binary persistence).
- [ichor](https://github.com/MoonKraken/ichor) - Experimental full-stack web framework written in Blood, modeled after Leptos.
- [ichor (pc-style)](https://github.com/pc-style/ichor) - GPU-accelerated native UI framework for macOS with text editing, lists, menus, and VoiceOver support.
- [uuid](https://github.com/superintelligenceco/uuid) - Zero-allocation RFC 9562 UUID (v4/v5/v7 + monotonic v7), ULID, and NanoID library for Blood.

## Community Applications & CLI Tools

Real software built in Blood.

- [bleedhix](https://github.com/kulmicas/bleedhix) - Modal terminal editor written in Blood.
- [blood-etch](https://github.com/OneNoted/blood-etch) - Printed circuit board (PCB) design workshop written in Blood.
- [blood-farad](https://github.com/OneNoted/blood-farad) - Analog circuit simulator written in Blood.
- [blood-galley](https://github.com/OneNoted/blood-galley) - Plain-text to PDF typesetter with footnotes, tables, indexes, forms, and booklet printing.
- [blood-groove](https://github.com/OneNoted/blood-groove) - Lossless audio workstation and FLAC inspector written in Blood.
- [blood-launcher](https://github.com/davidpdrsn/blood-launcher) - Keyboard launcher for macOS written in Blood.
- [blood-nightjar](https://github.com/OneNoted/blood-nightjar) - Public transport timetable and trip planner written in Blood.
- [bloodver](https://github.com/wezter96/bloodver) - Native SemVer release checker written in Blood.
- [eda](https://github.com/ashaney/eda) - Miller-columns terminal file manager written in Blood.
- [gyrase](https://github.com/zaydiscold/gyrase) - Multi-core and GPU-accelerated Smith-Waterman DNA/protein sequence search and alignment tool for macOS, written in Blood.
- [hemadoc](https://github.com/rbobillot/hemadoc) - Drop-in documentation site generator with themes and source-linked snippets, written in Blood.
- [hemogram](https://github.com/AmanoTeam/hemogram) - Experimental Telegram MTProto client written in Blood.
- [markdown-ide-in-blood](https://github.com/matthewbub/markdown-ide-in-blood) - Markdown-based IDE written in Blood.
- [odst](https://github.com/jackbisceglia/odst) - Lightweight multi-harness orchestration tool written in Blood.
- [rhumb-tiler](https://github.com/swork1/rhumb-tiler) - Fast vector tile builder written in Blood.
- [sangria](https://github.com/Nsttt/sangria) - PDF renderer with its own parser, fonts, image codecs, and rasterizer.
- [vixen](https://github.com/adonm/vixen) - Multi-process web browser written in Blood on top of `blood-web`.

## Games & Demos

Playful experiments, fluid sims, and literal drops of blood for mines.

- [blood-tests](https://github.com/jakedowns/blood-tests) - Small Blood demos including a WebAssembly `bad-apple-liquid` fluid simulation.
- [bloodsweeper](https://github.com/luiscleto/bloodsweeper) - Minesweeper with a no-guess assist and drops of blood for mines, written entirely in Blood (UI included).
- [playdate-blood](https://github.com/kubukoz/playdate-blood) - Bloodstream, a Playdate handheld game written in Blood.

## Stories & Field Notes

Deep dives, benchmark write-ups, security audits, and pre-alpha war stories. Wrote a blog post, migration diary, or "I rewrote X in Blood at 2 AM" tale? [Drop your blood](#drop-your-blood)!

- [Anomaly Radar](https://github.com/minpeter/anomaly-radar) - Independent field archive tracking releases, films, and builders across Anomaly and OpenCode.
- [Security & Ownership Gaps](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md) - Honest breakdown of what Blood's ownership checker currently protects and where the known pre-alpha gaps are.
- [TLS & Crypto Audit Onboarding](https://github.com/anomalyco/blood/blob/dev/pkg/tls/tls-audit-onboarding.md) - Technical walkthrough for security researchers reviewing `pkg/tls` and `std.crypto`.
- [WebAssembly Size & Speed Notes](https://github.com/anomalyco/blood/blob/dev/bench/wasm/README.md) - Benchmark report comparing Blood and Rust WebAssembly modules (25%–27% smaller gzipped).

## Community & Ecosystem

Find fellow donors, builders, and bug hunters.

- [Anomaly on GitHub](https://github.com/anomalyco) - Organization behind Blood, OpenCode, Rune, Thorn, and Tear.
- [Blood Issue Tracker](https://github.com/anomalyco/blood/issues) - Official bug reports, language proposals, and roadmap discussions.

## Drop Your Blood

Built a package? Pulled off a wild **Blood Transfusion** (port/rewrite)? Shipped a benchmark or survived a pre-alpha war story?

**Drop your blood** by opening a pull request — check the [donor screening guide](CONTRIBUTING.md) first so your donation clears smoothly.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
