# Wasm exception handling in WAMR's fast interpreter (legacy EH)

Status: implemented on top of WAMR 2.4.6, not upstreamed. Tested on x86-64
and x86-32, including the 32-bit path without unaligned access that
Xtensa and most microcontrollers take (see "Testing"). Not run on a
device yet. Not upstreamed. Upstream WAMR has exception handling only in
the classic interpreter; its fast interpreter answers `try` and `throw`
with "unsupported opcode".

The AOT side is in [aot_exception_handling.md](aot_exception_handling.md).
This is the same design, carried over to the interpreter.

## Scope

- The **legacy** proposal: `try`, `catch`, `catch_all`, `throw`, `rethrow`,
  `delegate`, which is what clang emits for `-mexception-handling` (and C
  `setjmp`/`longjmp` with `-mllvm -wasm-enable-sjlj`).
- Not supported: `try_table`/`throw_ref`/`exnref`, GC together with EH (a
  configure error), multi-module tag linking. An exception does not cross
  a host or native frame: one that reaches the host call it started in
  ends that call with `"Exception: uncaught wasm exception"`, as a trap
  does.

## Design

As in AOT, the handler is found **by code position**, never by a
run-time stack of `try` entries. Nothing runs when a `try` is entered or
left, so a program that never throws runs the same code as without EH.

**The regions table (loader).** For each function the loader builds
`WASMFunction.fast_eh`: one `WASMFastEHRegion` per `try`, in source order.
A region has:

- its body's span in the compiled code, `[body_start, body_end)`;
- its clauses: for each `catch $tag`, the tag, the handler's code address,
  and the frame slot of each value the clause starts with; and the
  `catch_all` address;
- `next`, where the search goes when no clause matches: the enclosing
  `try` whose body contains this one, or for `delegate` the `try` its
  label names (resolved here, at load); -1 is the caller;
- `record_offset`: frame slots, at the try block's base, that keep the
  caught exception (tag, then payload) for `rethrow`.

The fast interpreter's loader compiles each function twice; the first pass
creates the regions and clauses, the second fills in code addresses and
slots, in the same order.

**Compiled code.**

- `try` and `delegate` emit nothing (a `try` with block parameters first
  copies them to its block's slots, as `block` and `loop` do).
- `catch` and `catch_all` close the segment before them the way `else`
  closes an if's then-part: the segment's results are copied to the
  block's result slots and a jump to the `try`'s end follows. The clause's
  code starts after that jump. A clause therefore costs nothing unless an
  exception lands there.
- `throw $t` emits the tag and the frame slot of each payload value;
  `rethrow` emits the index of the region whose record holds the
  exception.

**Raise and search (interpreter).** `throw` and `rethrow` call
`fast_eh_raise`, a separate function kept out of the interpreter loop. It
copies the payload just above the frames (`wasm_stack.top`, checked
against the stack's end), so freeing frames while unwinding leaves it
intact. Then for each frame, starting with the current one:

1. take the innermost region whose body contains the position: the
   instruction for the current frame, the call for a caller;
2. a `delegate` region forwards to its `next`; another one is tried
   clause by clause, then `catch_all`; with no match it goes to its
   `next`;
3. with no region left, go to the caller, unless the caller is the host
   (its saved `ip` is NULL): then the exception is uncaught.

When a clause matches, the payload goes into the clause's value slots and
the record, the frames above are freed in one step, and the interpreter
resumes in that frame at the clause.

A trap is not an exception: it never reaches this code and no handler
catches it, as the spec requires.

**Why a separate function.** With the search written inside the
interpreter loop, a program that never throws ran up to 14% slower (x86-64,
GCC 11): the loop's one large function was compiled differently. With the
search in `fast_eh_raise` the loop has two small handlers more and the
difference is within run-to-run noise.

## What was borrowed

The design above is ours (the AOT one). Some points were taken from the
fast-interpreter EH work by rebeckerspecialties, branch
`feat/legacy-eh-fast-interp-full`, proposed as rebeckerspecialties
#1/#2 and airbus-forks #2 and closed without review:

- the per-function table of `try` regions built by the loader, filled in
  over its two passes;
- the clause's value slots, and copying a result-typed `try`'s results
  before its first clause, as `else` does;
- their bug fixes, used as a checklist: a build with SIMD off,
  polymorphic stacks at `throw`, and per-frame state.

Not taken:

- their run-time stack of `try` entries, which goes stale when a branch
  leaves a `try`. That loader refuses such a branch inside a loop, and the
  MicroPython VM has 12 of them, one in its main bytecode loop.
- their payload held in the throwing frame, which traps when the
  exception crosses a function. In the MicroPython VM, every throw
  crosses one: the only `throw` is in `__wasm_longjmp`.

## Files

- `core/iwasm/interpreter/wasm.h`: `WASMFastEHRegion`, `WASMFastEHCatch`,
  `WASMFunction.fast_eh`/`fast_eh_count`.
- `core/iwasm/interpreter/wasm_loader.c`: the regions table
  (`fast_eh_*`), and code for `try`, `catch`, `catch_all`, `throw`,
  `rethrow`, `delegate` and the `end` of a `try` in
  `wasm_loader_prepare_bytecode`. `reserve_block_ret` treats `catch` and
  `catch_all` like `else` (`RESERVE_ELSE_LIKE`). Two branch-info
  emissions are now skipped in the fast-interpreter build: for
  `delegate` (`check_branch_block_for_delegate`), which is not a branch,
  and for `rethrow` (`wasm_loader_check_br`), which names a `catch` but
  does not branch to it.
- `core/iwasm/interpreter/wasm_interp_fast.c`: `fast_eh_raise` and the
  opcode handlers.
- `build-scripts/config_common.cmake`: EH with the fast interpreter
  allowed; refused only together with GC.

## Testing

All of the following pass:

- **WAMR spec suite** (`tests/wamr-test-suites/test_wamr.sh -s spec -e -t
  fast-interp`, after allowing fast-interp in its EH mode filter): the core
  suite plus `throw`, `tag`, `try_catch`, `rethrow` and `try_delegate`.
  On x86-64, 90 pass and 0 fail; under AddressSanitizer the same; on
  x86-32, 88 pass and 0 fail. The 5 skips are the multi-module cases. The
  build without EH passes all 85 of its cases.
- **The 34-case module used for the AOT support**
  ([aot_exception_handling.md](aot_exception_handling.md), "Testing"),
  compared with V8: x86-64 Debug and Release, x86-32, x86-32 without
  unaligned access, and under AddressSanitizer.
- **The MicroPython VM** built with clang's wasm-EH setjmp
  (`-mexception-handling -mllvm -wasm-enable-sjlj`), five programs
  including deep recursion and exceptions in loops: after 1 and after 300
  calls of its cycle function,
  linear memory is identical to V8's, byte for byte, on x86-64, x86-32
  and x86-32 without unaligned access.
- **An embedder's debugger tests**, which stop and resume a MicroPython
  program by `longjmp` out of its line hook: 11 of 11 with this
  interpreter. With the stock fast interpreter, as a control, 3 fail.

Two bugs were found by these tests and fixed: a constant's negative slot
offset added to an unsigned index, and the branch info that the loader
emitted for `rethrow`. That second bug is upstream's, unseen because
upstream's fast interpreter never ran `rethrow`.

## Results

x86-64, one core: the mean time of one call of a program's cycle
function, over 3,000 calls (classic: 500). "Asyncify" and "wasm EH" are
the two ways of building MicroPython's setjmp; "C only" is a small program
without MicroPython.

| Program | Fast, no EH build | Fast, this EH | Classic + EH, 1,024-entry cache |
|---|---|---|---|
| C only | 5.0 µs | 5.1 µs | 9.8 µs |
| Python loop, Asyncify | 246–265 µs | 260–269 µs | 1,103 µs |
| Python loop, wasm EH | refused | **149 µs** | 717 µs |
| Python stress2, Asyncify | 704–710 µs | 708–710 µs | 3,020 µs |
| Python stress2, wasm EH | refused | **271 µs** | 1,669 µs |
| Python stress, wasm EH | refused | 590 µs | 2,860 µs |
| Python deep recursion, wasm EH | refused | 92 µs | stack overflow at 256 KB |

The same Python program built with wasm EH runs 1.7× (loop) to 2.6×
(stress2) faster than its Asyncify build, on the same interpreter, and
4.8× to 6.2× faster than on the classic interpreter. The Asyncify rows
show what the EH build costs a program that never throws; the ranges
overlap, so it is within noise.

## Limits and open items

- Not run on a device yet. The 32-bit path without unaligned access,
  which the ESP32 uses, is tested on x86-32.
- A handler search is linear in the function's `try` count; it runs only
  when something throws.
- The rethrow record takes 1 + the module's largest tag payload frame
  slots per `try` with clauses.
- The new format (`try_table`, `exnref`) is not supported. The MicroPython
  VM works unchanged in it, which was checked in V8.
