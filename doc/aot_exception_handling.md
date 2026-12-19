# Wasm exception handling in WAMR AOT (legacy EH)

Status: implemented on top of WAMR 2.4.6, not upstreamed.
Conformance-tested on x86-64 and i386, run on an ESP32-S3 (see "Testing"
and "Results"). Upstream WAMR has exception handling only in the classic
interpreter; AOT support is open as
[#3753](https://github.com/bytecodealliance/wasm-micro-runtime/issues/3753).
The fast interpreter's support, with the same design, is described in
[fast_interp_exception_handling.md](fast_interp_exception_handling.md).

## Scope

- The **legacy** proposal: `try`, `catch`, `catch_all`, `throw`, `rethrow`,
  `delegate`. This is what clang emits by default for
  `-mexception-handling` (C++ exceptions, and C `setjmp`/`longjmp` with
  `-mllvm -wasm-enable-sjlj`).
- Not supported: `try_table`/`throw_ref`/`exnref` (the standardized
  proposal), GC together with EH, multi-module tag linking. Payload value
  types: i32, i64, f32, f64. `wamrc` rejects anything else with an
  error, never with wrong code.

## How other runtimes do it

| Runtime | Unwinding | Handlers | Cost when nothing throws |
|---|---|---|---|
| **WasmEdge** LLVM AOT ([#5168](https://github.com/WasmEdge/WasmEdge/pull/5168), 2026) | a pending-exception tag pointer, polled after every call | the innermost `try_table`'s static dispatch block (`getEHDispatchTarget`), else return | one load and branch per call |
| Wasmer (LLVM) | native: `invoke`/`landingpad`, `__gxx_personality_v0` | landing pads, DWARF unwind tables | zero per call; large tables, a platform unwinder |
| Wasmtime/Cranelift | `try_call`, a frame-pointer walk over per-call-site handler tables | handler tables | zero per call; a `try_call` clobbers all registers; unwinder stubs for x86-64/aarch64/riscv64/s390x only; exnref only |
| wasm2c | `setjmp` per `try`, `longjmp` to throw | C control flow | a `setjmp` per `try` entry |
| WAMR classic interpreter | the interpreter's own frames | `find_a_catch_handler` over the control stack | none |

WAMR AOT targets microcontrollers (Xtensa, ARM Cortex-M, RISC-V 32) where
there is no unwinder, no DWARF tables, and code size is the scarce
resource. WasmEdge's design is the only one of these that needs none of
that, and WAMR AOT already does half of it: on targets with software
bounds checks (every 32-bit target) a trap sets `cur_exception` and every
wasm-to-wasm call is followed by "load the first byte of `cur_exception`,
branch to the return block if nonzero" (`check_exception_thrown`). This
design extends that existing mechanism instead of adding a second one.

## Design

**Throw.** `throw $t` stores the payload into a scratch cell array in the
frame, calls `aot_exce_throw(inst, t, cells, n)`, and branches to the
*exception target* (below). The helper records tag and payload in
`AOTModuleInstanceExtra` and writes `"Exception: uncaught wasm exception"`
into `cur_exception`, so the existing post-call checks fire in every
caller. It sets the exception locally, unlike a trap: it is not
propagated to the other threads of a cluster, and it does not go through
`snprintf`.

**Exception target.** At any point of a function, the innermost enclosing
`try` whose body (not a catch clause) contains that point owns a dispatch
block, created on first use; with no such `try`, the target is the
function's return block. Every post-call check (`check_exception_thrown`,
`check_call_return`) branches to that target instead of always to the
return block. A `try` nobody can throw into gets no dispatch block, and
its catch clauses are dead code that LLVM deletes.

**Dispatch.** At the end of the try body the dispatch block calls
`aot_exce_get_tag(inst)` once: the pending tag index, or -1 if
`cur_exception` is a trap. The catch clauses form a chain of compares:
`catch $t` tests `tag == t`, `catch_all` tests `tag >= 0` (traps are never
caught). What no clause takes branches, at `end`, to the exception target
of the enclosing block, so it propagates outward, frame by frame.
`delegate L` branches the dispatch block straight to the exception target
seen from label `L`.

**Catch.** A clause starts with `aot_exce_catch(inst, rec, cap)`, which
copies `[tag, cell count, cells...]` into a per-`try` record in the frame
and clears the exception. The clause pushes the payload from the record.
`rethrow L` re-throws the record of the clause `L` names.

**Unreachable code.** WAMR skips unreachable code to the next `else` or
`end`. For a `try`, it skips to the next `catch`, `catch_all`,
`delegate` or `end` instead (`goto_try_seg_end`), so catch clauses after
a body ending in `throw`/`br`/`unreachable` are still compiled. Each
segment's end comes from the loader's `wasm_loader_find_block_addr`,
which already stops at those opcodes.

**Hardware bounds checks** (x86-64, aarch64). There a trap leaves all
wasm frames at once through a signal and `longjmp`, so WAMR emits no
post-call checks and the return block re-raises. In a module with tags
(`comp_ctx->enable_exce_handling`) the compiler emits the post-call
checks anyway, and the return block returns instead of re-raising:
exceptions must unwind frame by frame so outer frames can catch them.
Traps keep the hardware path.

**Tag identity.** The module-local tag index (imports first). One module
per instance, so this is exact. An imported tag is matched by index like
a defined one; cross-module identity is not implemented.

## ABI and compatibility

- **No AOT file format change.** The three helpers are runtime symbols
  resolved by name, registered in `REG_COMMON_SYMBOLS`
  (`aot_reloc.h`), so XIP/indirect mode works too. A runtime without
  them refuses to load an EH `.aot` with "resolve symbol ... failed",
  never runs it wrong.
- **Runtime:** `WASM_ENABLE_AOT_EXCE_HANDLING` (default 1) builds the
  helpers and the state in `AOTModuleInstanceExtra`; it is independent of
  `WASM_ENABLE_EXCE_HANDLING`, which is the interpreter and loader
  support. No offset that AOT code reads changes.
- **Compiler:** `wamrc` must be built with `WAMR_BUILD_EXCE_HANDLING=1`
  (its loader must accept the opcodes). Modules without tags compile
  exactly as before.
- **Cost when nothing throws:** on 32-bit targets, none beyond today
  (the checks exist already); on 64-bit hardware-bounds-check targets, a
  load and branch after each call in modules with tags only.

## Files

- `core/iwasm/compilation/aot_emit_control.c`: try/catch/catch_all/
  delegate/throw/rethrow, the exception target, the unreachable-code skip.
- `core/iwasm/compilation/aot_emit_function.c`: post-call checks branch
  to the exception target; emitted in modules with tags; the return block
  does not re-raise there.
- `core/iwasm/compilation/aot_compiler.c`: opcode dispatch.
- `core/iwasm/compilation/aot_llvm.[ch]`: block/function state; tags enable
  EH codegen; the largest payload sizes the catch records.
- `core/iwasm/aot/aot_runtime.[ch]`, `aot_reloc.h`: the helpers.
- `core/iwasm/interpreter/wasm_loader.c`: `wasm_loader_find_block_addr`
  did not skip a nested `catch`'s tag index (read as an opcode for tag
  indices >= 2).
- `core/config.h`: `WASM_ENABLE_AOT_EXCE_HANDLING`.

## Testing

The tests are not in this repository yet; they were run as follows.

- **A module of 34 cases, checked against V8:** catch by tag,
  `catch_all`, rethrow from nested clauses, `delegate` to an outer label
  and to the caller, multi-value and i64/f32/f64 payloads, throws through
  `call_indirect`, traps that must not be caught, code after a body that
  ends in `throw`, a `try` nobody throws into. Each case runs through
  `wamrc` and `iwasm` on three paths: x86-64 with
  hardware bounds checks, x86-64 with `--bounds-checks=1` (software
  checks, as on every 32-bit target), and i386. All 34 match V8 on all
  three.
- **A sequence test:** a sequence of throws and catches over one instance,
  checking that no exception state survives a catch (`deep(500)` and the
  rest). Passes on x86-64 and i386.
- **A real program:** MicroPython built with clang's wasm-EH setjmp
  (`-mexception-handling -mllvm -wasm-enable-sjlj`). Its Python state
  after thousands of scans of two exception-heavy programs is identical
  to the same program built with Asyncify, on V8, WAMR AOT x86-64, WAMR
  AOT i386 and on the ESP32-S3 (Xtensa, XIP).

**Found on the way:** WAMR's classic interpreter, which upstream does
support EH in, gets `rethrow`, rethrow-all, nested rethrow (the payload
is lost) and multi-value payloads wrong on these cases. Not fixed here:
the interpreter is not what this branch is about.

## Results

MicroPython's VM compiled to wasm, with three ways of building its
`setjmp`, running a small Python program called once per cycle. Times are
medians of 5 runs per cycle; the S3 is an ESP32-S3 N16R8, PSRAM 80 MHz,
code XIP from flash.

| | Asyncify | Unwind-only Asyncify | **Wasm EH (this branch)** |
|---|---|---|---|
| `.wasm` | 230 KB | 138 KB | 120 KB |
| S3 `.aot` | 476 KB | 272 KB | 250 KB |
| x86-64, loop program | 12.6 µs | 9.9 µs | 8.5 µs |
| i386, loop program | 20.3 µs | 17.5 µs | 12.7 µs |
| S3, loop program, 32 KB icache | 2,310 µs | 1,559 µs | 1,239 µs |
| S3, exception-heavy program | 39.8 ms | 13.1 ms | 10.7 ms |

The wasm-EH column needs one change to MicroPython as well (below).

**What the compiler's EH lowering costs, and where it is fixed.** clang
lowers `setjmp` with wasm EH to a `try` around the rest of the function.
LLVM's `WinEHPrepare` (wasm sets `DemoteCatchSwitchPHIOnly=false`)
demotes every value live into the catch to a stack slot and stores it
before every call that may throw. In MicroPython's
`mp_execute_bytecode`, which calls `nlr_push` (its setjmp) and then runs
the bytecode loop in the same function, that was 13 values stored before
each of 79 calls: 1,159 stores, and on Xtensa 29.7 KB of code for one
function. This is not this branch's code generation; V8 runs the same
wasm. The fix is in the program: move the setjmp out of the hot function.
Splitting `mp_execute_bytecode` into a small function that owns
`nlr_push` and a body without it leaves 142 stores, 12.3 KB on Xtensa.

**Tried and dropped:** marking the post-call exception edge cold with
branch weights. It did not reduce the spills and cost 1-2 µs per scan on
i386 for modules without tags.

## Limits and open items

- The standardized proposal (`try_table`, `throw_ref`, `exnref`) is not
  implemented. clang still emits legacy EH by default.
- No conformance run on ARM or RISC-V yet. Nothing in the design is
  target-specific (it is branches and calls to runtime helpers), but it
  has run on x86 and Xtensa only.
- An exception is a wasm exception string in `cur_exception` while it is
  in flight. An embedder that reads `wasm_runtime_get_exception()` from
  inside a native function called during unwinding would see it; none
  does today.
- To be upstreamed with a proposal against #3753 once it has run on ARM.
