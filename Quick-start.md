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

Take the demo from this repository and point the compiler at it. The name is the file path without the `.an` extension.

```
anlec build demos/en/physics-engine/physics-engine
```

The output goes to `build/debug/physics-engine.exe`.

## 4. Run it

```
./build/debug/physics-engine.exe
```

The program prints five lines, the last being `benchmark done, collisions: 7343`.

## Backends

The prebuilt binary carries the C backend only. `--backend llvm` reports that the build does not include it. A binary with both backends is produced by building from source with LLVM 18.1 installed.

## 中文速览

1. 从 Releases 下载 `anlec-v0.2.0-windows-x64.zip`，解压得到 `anlec.exe`
2. 确保 `clang` 在 `PATH` 里，或用 `ANLE_CC` 指向它；clang 还需要一个链接器（MSVC 的 `link.exe` 或 `lld-link`）
3. `anlec build demos/en/physics-engine/physics-engine` —— 名字是去掉 `.an` 的路径
4. 产物在 `build/debug/physics-engine.exe`
5. 预构建版只含 C 后端；要用 LLVM 后端需从源码构建
