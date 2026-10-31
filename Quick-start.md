# Quick start

## 1. Get a compiler

Download `anlec-v0.2.0-windows-x64.zip` from [Releases](https://github.com/yuxin-lin52/Anle/releases) and extract it. The archive holds a single file, `anlec.exe`, built with the C backend.

Building from source is described in the [README](https://github.com/yuxin-lin52/Anle#building).

## 2. Have a C toolchain

`anlec` writes C source and hands it to `clang` for the final link. Put `clang` on `PATH`, or set `ANLE_CC` to its full path. Clang itself needs a linker: `link.exe` from MSVC, or `lld-link`.

```
anlec --version
```

## 3. Compile something

Take the demo from this repository and point the compiler at it. The name given to `build` is the file path without the `.an` extension.

```
anlec build demos/en/physics-engine/physics-engine
```

The output lands in `build/debug/physics-engine.exe`.

## 4. Run it

```
./build/debug/physics-engine.exe
```

The program prints five lines; the last is `benchmark done, collisions: 7343`.

## Backends

The prebuilt binary carries the C backend only. Asking for `--backend llvm` reports that this build does not include it. A binary with both backends comes from building the source with LLVM 18.1 installed.
