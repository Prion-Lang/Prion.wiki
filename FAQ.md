# FAQ

## Why is every read written as `call val "name"`?

There are no bare identifiers. Every read states whether it reads a value, a function, or a block, and every cross-block reference states where it comes from. The cost is verbosity; the benefit is that a reader never has to search upward to learn what a name is.

## Why do indices start at 1?

It matches the inclusive range operator: `for i in 1~5` covers 1 through 5, so `items[1]` and the first element of that range agree.

## Where does memory come from, and when is it released?

Reclamation points are computed from the block structure at compile time. When a block's chain finishes, the storage that belongs to it is released as a unit; there is no per-object reclamation and no collector running alongside the program.

The generated code currently embeds a runtime allocator. The intent is for the compiler to emit code where memory is managed directly by the target; that turned out to be harder than expected, so the present version ships the allocator inside the generated C. It is a known deviation, recorded in the README.

## Is indentation significant?

No. A block opens with `:` and closes with a `;` on a line of its own. Examples are indented because it makes the structure easier to scan.

## Can I propose a change to the syntax?

Not at the moment. The syntax is not frozen, and accepting a proposal would commit the project to an interface that may later be removed. Bug reports, documentation fixes and tooling are welcome — see [Contributing](https://github.com/yuxin-lin52/Anle/blob/main/CONTRIBUTING.md).

## The compiler rejected my program with E201. What is it?

E201 is a name error: the name was never created, or it was created in a different block. Names are created once with `add`, and a name from another block has to be reached through a reference.

## Where do I report a bug?

Open an issue using the bug template. Include `anlec --version`, the smallest program that shows the problem, and the command you ran. For security problems use private vulnerability reporting instead — see [SECURITY.md](https://github.com/yuxin-lin52/Anle/blob/main/SECURITY.md).
