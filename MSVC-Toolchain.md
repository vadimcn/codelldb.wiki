The default toolchain installed on Windows by Rustup is the x86_64-pc-windows-msvc toolchain. This toolchain does not include Rust-specific formatters for LLDB, as it is assumed that users will primarily use WinDbg or Microsoft Visual Studio's debugger for this target.

If you still would prefer to use CodeLLDB for debugging, you have two options:

- **Use the x86_64-pc-windows-gnu Toolchain to compile your Rust project**: This option ensures full LLDB visualization support for Rust types, including common collections like strings and vectors.

- **Compile with the x86_64-pc-windows-msvc Toolchain but Use LLDB Formatters from x86_64-pc-windows-gnu**: To use this option, install the x86_64-pc-windows-gnu toolchain and configure CodeLLDB to load its formatters by adding the following entry to your workspace configuration:

`"lldb.script-lang.rust.toolchain": "x86_64-pc-windows-gnu"`

This setup is less ideal because of differences in the debug information layout for Rust enums when targeting MSVC, meaning that enums will not be visualized correctly. However, LLDB formatters will work for standard collections like strings and vectors.