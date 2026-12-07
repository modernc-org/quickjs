# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`modernc.org/quickjs` is a **pure-Go, CGo-free embeddable JavaScript engine** (most of ES2025). It is an
idiomatic Go wrapper around `modernc.org/libquickjs` — the Bellard QuickJS C library mechanically
transpiled to Go with `ccgo`. There is no C compiler, no CGo, and no shared library involved; the
whole engine cross-compiles as ordinary Go. Confirm this before reaching for CGo: `grep -rn 'import "C"'`
returns nothing.

## Build, lint, test

The workflow is driven by the `Makefile`, not by bare `go` commands.

```sh
make editor        # primary build+lint gate: gofmt -s -w, go test -c (compile only),
                   #   go build generator.go, go install ./..., staticcheck
make test          # go test -failfast -v -timeout 24h -count=1 ./...
make shorttest     # same, adds -short (skips long-running cases)
make leak          # go test -v -run TestMemgrind2 -tags=libc.memgrind  (leak detection)
make benchmark     # delegates to ./compare (see below)
make build_all_targets   # cross-build + compile test binary for all 14 GOOS/GOARCH, ±libc.memgrind
```

Run a single test / subtest:

```sh
go test -run TestEval -v            # one test
go test -run 'TestEval/eval1' -v    # one subtest (t.Run subtests are common here)
```

Lint tools used: `gofmt -s`, `staticcheck`, `golint`. Always run `gofmt -s -w .` (or `make editor`)
before considering a change done.

### Local dev environment

**There is normally no `go.work`.** The whole repo — including `make benchmark` in `compare/`, which
reaches the root module through its `replace` — builds and tests in plain module mode. `go.work` is
untracked (global gitignore) and `make clean` deletes it; treat it as a temporary tool, not config.

Create one with `make work` for exactly one situation: **co-developing the sibling checkouts** of the
transpiled dependencies, `../libc` (`modernc.org/libc`) and `../libquickjs` (`modernc.org/libquickjs`).
Changes to the value representation or new binding surface usually need an unreleased `libquickjs`
next door. Delete it (`make clean`, or `rm -f go.work go.work.sum`) once those land in a release, or
the tree keeps building against whatever is in the sibling working copy rather than the pinned version.

While a `go.work` exists it must keep listing `./compare`: a workspace is found by walking up from the
cwd, so it also governs builds inside `compare/`, which then fail with `main module
(modernc.org/quickjs) does not contain package modernc.org/quickjs/compare`. `make work` also stamps
the current toolchain into the `go` line — a `go.work` left over from an older toolchain, below
`compare/go.mod`'s `go` version, breaks `make benchmark` with `module . listed in go.work file
requires go >= …`.

### Memgrind (leak detection)

`memgrind_test.go` is guarded by `//go:build libc.memgrind`. The `libc.memgrind` tag swaps in libc's
allocation-tracking allocator. Because JS `Value`s are reference-counted C objects, leak tests are the
canonical way to validate `Dup`/`Free` pairing — see the `TestMemgrind` doc.

## Architecture

### The three-layer stack

1. **`modernc.org/libquickjs`** (external) — transpiled QuickJS. Symbol conventions to know when
   editing the wrapper: `lib.X*` = exported C functions (e.g. `XJS_NewRuntime`, `XJS_Eval`),
   `lib.T*` = C types (`TJSValue`, `TJSRuntime`, `TJSContext`, `TJSAtom`), `lib.E*` = enum constants
   (`EJS_TAG_NULL`), `lib.M*` = macro constants (`MJS_EVAL_TYPE_GLOBAL`, `MCONFIG_VERSION`). Every
   transpiled C function takes a `*libc.TLS` as its first argument.
2. **`modernc.org/libc`** (external) — C-runtime emulation. `libc.TLS` is the emulated thread-local
   storage / C stack; memory the engine touches is allocated via `libc.Xcalloc`/`libc.Xfree` and
   strings via `libc.CString` — **not** Go's GC heap.
3. **This package** (`quickjs.go` + friends) — the public Go API.

### Core types (quickjs.go)

- `runtime` (unexported): wraps `lib.TJSRuntime` plus its own `*libc.TLS`. One TLS per runtime.
- `VM` (the main handle): wraps a `lib.TJSContext` (a JS realm). Created by `NewVM()`, released by
  `Close()`. **Not safe for concurrent use by multiple goroutines** — same for `runtime` — except
  `Interrupt()`. Its fields are `intr` (set once, never cleared) plus an embedded `state` that `Close`
  zeroes as a whole; `*m = VM{}` would write `intr` and race with a concurrent `Interrupt`.
  `newRuntime` sets the stack limit to `lib.MaxStackSlots` explicitly: in libquickjs v0.13.1 and older
  `JS_NewRuntime` sets 1 MB, which the port's slot-counting stack check reads as a million slots, and
  infinite recursion then overflows the goroutine stack, a fatal error, before the engine throws. Newer
  libquickjs starts with `MaxStackSlots` (5000, ~one slot per plain JS call, 3-9 per level through
  built-ins); the call can go once `go.mod` requires such a version.
- `Value`: wraps a reference-counted `lib.TJSValue`. `Dup()`/`Free()` must be **strictly paired and
  properly nested** (the type doc spells out how this breaks across goroutines/channels). Getting this
  wrong causes leaks or use-after-free, caught by the memgrind tests.
- `Object`, `Atom` (= `lib.TJSAtom`), `HostFunc` (`func(args []any) (any, error)`).

### 32-bit vs 64-bit value representation — keep both in sync

`JSValue` uses NaN-boxing whose layout depends on pointer size. This is split across two files with
opposite build tags, and **any change to value encoding must be mirrored in both**:

- `quickjs64.go` (`//go:build !(386 || arm)`): `TJSValue` is a struct with an `.Ftag` field.
- `quickjs32.go` (`//go:build 386 || arm`): `TJSValue` is a `uint64` with explicit NaN-boxing bit math.

Both define the same set: `sizeofJsValue`, `null`, `undefined`, `newFloat`, `newBool`, `tag`,
`isException`, `jsvToInt32`, `jsvSetInt32`, `jsvToFloat64`, `jsvToPtr`.

linux/s390x is the only **big-endian** target and it makes the 64-bit union layout observable: `ccgo`
represents `JSValueUnion` as its widest member, an `uint64`, and accesses the narrow members in the
*value* domain (`JS_MKVAL` zero-extends into the low 32 bits, `JS_VALUE_GET_INT` truncates). So the
`int32`/bool payload lives in the low 32 bits, which are the *last* four bytes of the union on s390x.
Read and write it only through `jsvToInt32`/`jsvSetInt32` — a raw `*(*int32)(unsafe.Pointer(&v))`
silently decodes every JS integer and boolean as 0/false there. The float64 and pointer payloads are
as wide as the union itself, so those stay plain casts.

### C → Go callbacks

`fp(f)` extracts the raw code pointer from a Go func value (second word of the interface) so it can be
handed to C as a function pointer (used for the interrupt handler, host functions, module loaders).
Go functions exposed to JS via `RegisterFunc`/`RegisterHostFunc` are kept alive in package-global
registries keyed by an int32 "magic": `goFuncs` (+ `freeMagic` for reuse) under `goFuncsMu`, magics
handed out by the `staticMagic` atomic counter. Custom module loaders live in `customLoaders` under
`customLoadersMu`. These globals are process-wide, not per-VM.

`RegisterFunc` defines the global property with `JS_NewCFunction2` + `JS_DefinePropertyValueStr`.
Never use `JS_SetPropertyFunctionList` on an object that may already have the property: it `abort()`s
the process.

A Go panic must never unwind through the engine: it leaves `rt->current_stack_frame` pointing at dead
frames, and the next error walks them (hang or crash). `callGo` recovers into `hostPanic`, which keeps
the value in `m.panicked` and throws an uncatchable `InternalError` (as the engine does for an
interrupt). Other Go code called from C goes through `hostCall` (module loader, normalizer).
`leave()` and `errFromException()` re-panic with the original value in the Go code that called JS.

`runtime.Goexit` (`t.Fatal`) and a panic in the engine itself cannot be kept out. Every Go/engine
boundary (`enter`/`leave`, and `hostEnter`/`hostEnded` in `callGo` and `hostCall`) checks
`Fcurrent_stack_frame` against where it was. A mismatch marks the VM `abandoned`, and from then on
no engine code may run: closures over the dead frames hold non-detached var_refs, and freeing one
writes to the freed TLS frame and alloca buffer. `enter` and `usable()` panic with `abandonedPanic`,
`Value.Free` does nothing, and `Close` skips `JS_FreeContext`/`JS_FreeRuntime` and leaks them. A new
entry point that uses the engine before `enter`, or without it, must call `usable()` first. A deferred
free runs while the panic goes up, before `leave` sees it: write `defer m.free(v)`, which makes the
same check, never `defer lib.XFreeValue(...)`.

### Strings between Go and Javascript

Every string crossing the boundary goes through `m.toJS` (Go -> JS) or `m.fromJS` (JS -> Go), never
`validUTF8`/`wellFormed` directly: those two pick by `VM.SetWTF8`. By default a lone surrogate
becomes U+FFFD both ways (v0.26.0); with `SetWTF8(true)` it crosses as its three-byte form, which
`JS_ToCStringLen2` writes and `JS_NewStringLen` decodes, and any other invalid byte from Go still
becomes U+FFFD. modernc.org/webview needs the lossless mode for a DOM kept in Go. A new site with no
`VM` at hand has to get one (the module callbacks use `state.vm`), or pass ASCII. Anything converted
through encoding/json (structs, `Call` arguments of other types, `Object.Into`) gets U+FFFD in
either mode.

### Interrupt / eval timeout

Each `VM` owns an `interruptData` struct (allocated in libc memory) holding `interrupt int32` and
`timeLimit int64`, the deadline in nanoseconds of the monotonic clock (`monotonic()`, `deadline()`).
Every eval-family entry point (`Eval`, `EvalValue`, `Call`, `CallValue`, `ExecutePendingJobs`, …)
starts with `m.enter()` + `defer m.leave()`. Only the outermost `enter` (`m.depth == 0`) calls
`configureInterrupt()` to re-arm the deadline from `m.timeout` and clear the flag: JS evaluated by a Go
function that JS called must neither extend the timeout nor swallow an `Interrupt`. The C-side
`interruptHandler` polls both fields. `SetEvalTimeout` sets the duration; `Interrupt()` reaches the
flag through `m.intr` (Go memory, mutex) so it is safe from any goroutine, also during and after
`Close`. When adding a new entry point that runs JS (also through a getter, setter, `toJSON` or
`toString`), use `enter`/`leave`, or neither the timeout nor the panic propagation applies, and
`hostDone` could read a stale deadline. `hostDone` runs when Go code called from JS returns: if the
VM is interrupted it throws the engine's uncatchable `InternalError: interrupted` in place of the
result. The engine polls only every ~10000 steps, and the poll could land inside a nested `Eval` every
time; a Go function that took that error for its own then kept the outer script running forever.

## Sub-packages and generated assets

- `fmt/` — package `modernc.org/quickjs/fmt` of *this* module (no `go.mod` of its own, unlike
  `compare/`); exposes Go's `fmt.Printf/Println/Sprintf/Sprintln` to a VM via `Register(obj Value)`
  (JS names are lower-cased, e.g. `fmt.println`).
- `intl/` — package `modernc.org/quickjs/intl`, also part of this module: an opt-in ECMA-402
  (`Intl.DateTimeFormat`, `Intl.NumberFormat`) implementation in Go, installed by
  `Register(vm *VM, opts ...Option)`. QuickJS has no `Intl` — neither Bellard's engine nor quickjs-ng
  implements it, so it is not a build option — and a page reaching for `Intl` gets a `ReferenceError`.
  Register also replaces the `toLocale*` methods, which ECMA-402 redefines in terms of those two
  constructors and whose QuickJS fallbacks silently ignore the `timeZone` argument.
  - The javascript surface lives in `intl.js` (`go:embed`ed by `intl.go`) and every formatting
    decision in Go; they trade JSON over five `RegisterHostFunc` bridges that the shim deletes from
    `globalThis` first thing. Each `Register` names them anew (a counter): a registered Go function
    stays until `Close`, so fixed names made a retry after a failed `Register` fail. `intl.js` is a
    function expression that `Register` calls with those names, and it puts `Intl` (with the marker
    `registered` looks for) on `globalThis` last. Nothing here touches a `Value`, so there is no
    `Dup`/`Free` discipline to get wrong — `intl/memgrind_test.go` guards that (and `make leak` now
    runs `./...`).
  - Locale data is en-US only: Go ships zoneinfo but no CLDR. The tables in `data.go` were extracted
    from ICU, not hand-written. Where CLDR data is missing the code falls back to something
    derivable (a GMT offset for a long time zone name, the code for a currency name), never to a
    guess.
  - `zones.go` lists the IANA identifiers (case-insensitive matching, rejecting `posixrules` and
    friends). It is generated by hand with `go run zones_gen.go` from the running toolchain's
    `lib/time/zoneinfo.zip`; there is deliberately no `go:generate` directive, as the builders run
    `go generate` and would each rewrite it from their own toolchain. A zone newer than the list
    still resolves, spelled exactly, if it is in one of IANA's regions (`newZone`).
  - **`intl/icu_test.go` is the check that matters** after touching a formatter: `TestAgainstICU`
    evaluates ~4000 expressions in both node's `Intl` and this package and fails on any difference
    not in its table of four known, documented ones. It skips when `node` is absent (so the fleet
    never runs it) and in `-short` mode. The spec says what the options mean; only CLDR knows that
    a minute beside an hour grows a leading zero while a minute alone does not — do not "fix" a
    formatter against the prose without running this.
- `compare/` — **separate module** (`modernc.org/quickjs/compare`, own `go.mod`) benchmarking this
  engine against `github.com/dop251/goja` and `github.com/fastschema/qjs` on two suites, printed by
  `benchreport.go` as one table each. `make benchmark` runs here.
  - `BenchmarkV8/<engine>/<benchmark>` — the V8 benchmark suite v7, the core of Octane and of what
    zoo.js.org measures: whole programs, the headline table. The files stay in
    `internal/arewefastyet/v8-v7` of the root module, where `memgrind_test.go` runs them as a leak
    test; the benchmark reads them through `../`. It times `run()` b.N times in one engine kept
    across the rounds of b.N (`Setup`, `TearDown` and the benchmarks before it in its suite run
    untimed: Decrypt needs what Encrypt leaves behind). Time/op ratios are the inverse of V8 score
    ratios. Never time the whole `BenchmarkSuite.RunSuites`: its harness runs every benchmark for a
    fixed ~2 s, so the total says little about speed (the pre-Oct-2025 harness did exactly that).
  - `BenchmarkCCGO`/`GOJA`/`QJS/<file>.js` — Bellard's micro benchmarks in `compare/testdata`, loops
    over one operation each, written to tune QuickJS. Fine for finding a slow operation, not a
    measure of how fast programs run.
  - fastschema/qjs evaluates in strict mode only (the flag field is unexported): five micro
    benchmarks are dropped for every engine because of it (`TestMain`, plus `date_parse.js` for a
    goja gap), and QJS skips Crypto and EarleyBoyer of the V8 suite, so its V8 geomean is over six
    suites.
  - `benchreport.go` exits non-zero when any benchmark failed, which fails `make benchmark` and keeps
    `generator.go` from recording a partial report.

  It is its own module so that the
  benchmark-only deps (goja, qjs, wazero, regexp2, …) and its newer `go` directive stay out of the
  library's `go.mod`, where every consumer would see them. `compare/go.mod` carries
  `replace modernc.org/quickjs => ../`, so the benchmarks always build the working tree and
  `go mod tidy` derives `libquickjs`/`libc` from the root `go.mod` — never hand-sync those versions.
  Its indirect requires are only lower bounds, and a bump in the root `go.mod` otherwise stops the
  benchmarks with `updates to go.mod needed`, so the `benchmark` target runs `go mod tidy` first.
  The `modernc.org/quickjs vX.Y.Z` require line is *not* resolved (the replace wins) and nothing reads
  it; keep it at or below the newest tag, `modernc.org/gomod`'s updater — the fleet's autodeps — errors
  out on a require ahead of the local clone.
- `internal/autogen/*.mod` — 14 per-`GOOS_GOARCH` snapshots of `go.mod`, maintained by the
  modernc.org builder's "autogen" feature (see `builder.json`); the recent "<arch> auto generate"
  commits are these. Don't hand-edit. Emptying them is how you ask the fleet to re-run `go generate`
  on every platform: the builder regenerates when the snapshot differs from the root `go.mod`.
- `testdata/benchmarks/<os>_<arch>.txt` — recorded benchmark output, one file per platform, first line
  `# root go.mod sha256 <hex>` recording what it was measured against.
- `generator.go` (`//go:build ignore`, standalone `package main`, run via `//go:generate go run
  generator.go`): runs `make benchmark` for the host platform and **rewrites the `# Performance` tables
  inside the `quickjs.go` package doc comment** from the geomean rows (`v8-geomean`, `geomean`) of
  every `testdata/benchmarks/*.txt`, `n/a` for a platform lacking one. If you edit those tables by hand
  they will be overwritten. The `CCGO:` label
  is the `modernc.org/libquickjs` version from the root `go.mod` — the engine that was measured; the
  `GOJA:`/`QJS:` labels come from `compare/go.mod`, where they *are* resolved.

  It benchmarks only when `testdata/benchmarks/<goos>_<goarch>.txt` is missing, its recorded
  fingerprint differs from the current root `go.mod` or it has no `v8-geomean` row (results from
  before the V8 table), then re-renders the tables unconditionally
  (rendering is idempotent, so a builder with nothing to measure commits nothing). Keying on the root
  `go.mod` makes "the fleet regenerated" and "these numbers are stale" the same event: the builder's
  own autogen gate compares that same file against `internal/autogen/<goos>_<goarch>.mod`. Nothing has
  to be bumped by hand to re-measure — but note a local `go generate` after a dependency bump does run
  the full benchmark suite.

## Supported platforms

14 combos (see the `quickjs.go` package doc and `builder.json`): darwin/{amd64,arm64},
freebsd/{amd64,arm64}, linux/{386,amd64,arm,arm64,loong64,ppc64le,riscv64,s390x}, windows/{amd64,arm64}.
Changes must keep `make build_all_targets` green across all of them.
