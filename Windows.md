## Debug Information Formats

On Windows, two [[ABIs](https://en.wikipedia.org/wiki/Application_binary_interface)](https://en.wikipedia.org/wiki/Application_binary_interface) are commonly used, each with its own native debug information format and corresponding Rust toolchain triple:

- MSVC ABI (`x86_64-pc-windows-msvc`): Used by Microsoft toolchains with the [PDB](https://llvm.org/docs/PDB/index.html) debug information format.
- GNU ABI (`x86_64-pc-windows-gnu`): Originated from Unix toolchains like GCC and LLVM, using the [DWARF](https://dwarfstd.org/) debug information format.

LLDB supports both formats; however, PDB support is still less complete than DWARF and may exhibit bugs, including occasional debugger crashes. For this reason, using DWARF (and therefore, the GNU ABI) is recommended whenever possible.

## Debugging Rust on Windows

The default toolchain installed on Windows by Rustup is the `x86_64-pc-windows-msvc` toolchain. This toolchain uses the PDB debug info format, and it is generally assumed that users will primarily use WinDbg or Microsoft Visual Studio's debugger for this target.

Since Rust 1.85.0, this toolchain includes Rust-specific LLDB formatters, so you can debug binaries built with it using CodeLLDB, but the debugging experience remains somewhat limited because LLDB does not yet fully support decoding Rust enums. However, LLDB formatters work correctly for standard collections such as strings and vectors.

For the best CodeLLDB debugging experience, use the `x86_64-pc-windows-gnu` toolchain, which produces DWARF debug information and provides complete LLDB visualization support for Rust types.

For more information on Rust toolchains for Windows, see the [Rustup Installation Guide for Windows](https://rust-lang.github.io/rustup/installation/windows.html).

## WSL Compatibility

CodeLLDB works in WSL2 instances, but not in WSL1, which lacks certain syscalls required by LLDB.