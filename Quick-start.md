# Quick start

## 1. Get a compiler

Download a build from [Releases](https://github.com/yuxin-lin52/Prion/releases):

| Archive | Platform |
|---|---|
| `prionc-0.3.0-windows-x64.zip` | Windows x64 |
| `prionc-0.3.0-linux-x64.tar.gz` | Linux x86_64 |

Each archive holds the compiler, a short README and the third-party notices. Nothing else is bundled.

```
prionc -V
```

Building from source is described in the [README](https://github.com/yuxin-lin52/Prion#building).

## 2. Have a C linker toolchain

`prionc` produces an object file and hands it to `clang` for the final link. Put `clang` on `PATH`, or set `PRION_CC` to its full path. LLVM itself is built into `prionc` and does not need to be installed separately.

On Windows the Microsoft Visual C++ runtime (`VCRUNTIME140.dll`, `MSVCP140.dll`) is required; it normally comes with clang or Visual Studio.

## 3. Compile something

Save this as `hello.an`. Files must be UTF-8 without BOM and use LF line endings:

```
#: main b
print("hello")
#: main d
```

A block opens with `#: name b` and closes with `#: name d`. The name given to `build` is the file path without the `.an` extension.

```
prionc build hello
```

The output lands in `build/debug/hello.exe` (or `build/debug/hello` on Linux). Use `--mode release` for optimized output in `build/release/`.

## 4. Run it

```
prionc run hello
```

This prints `hello`.

## Other commands

```
prionc check hello      # type-check only
prionc fmt hello.an     # format (--check verifies without writing)
prionc clean hello      # remove build output
prionc -h               # all options
```
