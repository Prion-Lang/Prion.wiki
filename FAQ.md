# FAQ

## Why is every read written as `call val "name"`?

There are no bare identifiers. Every read states whether it reads a value, a function, or a block, and every cross-block reference states where it comes from. The cost is verbosity; the benefit is that a reader never has to search upward to learn what a name is.

## Why do indices start at 1?

It matches the inclusive range operator: `for i in 1~5` covers 1 through 5, so `items[1]` and the first element of that range agree.

## Where does memory come from, and when is it released?

Allocation goes to the platform allocator. Reclamation points are computed at compile time from the block structure: when a block's chain finishes, the storage that belongs to it is released as a unit. There is no per-object reclamation, no reference counting and no collector running alongside the program.

The earlier independent C runtime was removed in 0.3.0. The runtime helpers are now emitted directly as compiler output, so a compiled program does not load a separate Prion runtime library.

## Is indentation significant?

No. A block opens with `#: name b` and closes with `#: name d`; a control-flow body opens with `:` and is closed by a lone `;` on its own line. Examples are indented because it makes the structure easier to scan.

## Do I need LLVM installed to use `prionc`?

No. LLVM is linked into the compiler itself. A C linker toolchain is still needed to produce an executable: put `clang` on `PATH`, or set `PRION_CC`.

## Why is string concatenation slower than C++?

Prion allocates once per concatenation and has no small-string optimization, which is the same model Rust uses. C++ keeps short strings inside the string object (SSO) and never touches the heap for them, and Zig's allocator is faster for small blocks. The measured numbers and the method are in [Performance](Performance).

## Can I propose a change to the syntax?

Not at the moment. The syntax is not frozen, and accepting a proposal would commit the project to an interface that may later be removed. Bug reports, documentation fixes and tooling are welcome — see [Contributing](https://github.com/yuxin-lin52/Prion/blob/main/CONTRIBUTING.md).

## The compiler rejected my program with E201. What is it?

E201 is a name error: the name was never created, or it was created in a different block. Names are created once with `add`, and a name from another block has to be reached through a reference.

## Where do I report a bug?

Open an issue using the bug template. Include `prionc -V`, the smallest program that shows the problem, and the command you ran. For security problems use private vulnerability reporting instead — see [SECURITY.md](https://github.com/yuxin-lin52/Prion/blob/main/SECURITY.md).

The language is under active development and may still contain unknown bugs; reports are welcome.
