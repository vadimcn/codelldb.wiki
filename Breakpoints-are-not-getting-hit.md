**Symptom**: Debugger does not stop on breakpoints / breakpoints are grayed out.

This usually means one of the two things:

1. **The debugger cannot locate debugging information for the module you are setting a breakpoint in.**<br>
  Please make sure that you are compiling with debug information emission enabled.   Most C++ compilers, as well as the Rust compiler, use -g flag for    this purpose.
2. **The path of the file you are setting a breakpoint in does not match path stored in module's debugging information.**  In turn, this may happen because: 
  - **You are debugging on a different machine than the program was compiled on.**  This includes compiling or debugging in a Docker container if the source tree is not mounted at exactly the same location.  To correct this, add `"sourceMap": { "<source tree path at compilation time>": "<source tree path during debugging>" }` to your launch configuration.   The latter path is usually `${workspaceFolder}`.
  - **Your build system or compiler rewrites source tree location embedded in the debugging information.**<br>
    - **Bazel** is one such build system.  In order to achieve repeatable builds, Bazel, makes source file paths relative to the current directory.  To fix, add `"sourceMap": { "/proc/self/cwd": "<source tree path>" }` to your launch configuration on Linux, or `"sourceMap": { ".": "<source tree path>" }` on MacOS or Windows. 
    - If debugging a **Rust** program, check whether the source path contained symlinks: rustc replaces symlinks with their targets when emitting debug info. To fix, add `"sourceMap": {"<original path>: "<symlinked path>"}`.

#### How to investigate:

- In a debugging session:
  - Use `debug_info list` command to list modules in the current debuggee, which have line-level debugging information.
  - Use `debug_info show <module name>` command to get a list of all source files (aka compilation units) present in the debugging information.
- Outside of a debugging session:
   - In [VSCode Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette), find and execute "LLDB: Command Prompt" command.
   - Use `debug_info show --file <module path>` command at the prompt.

If you don't see your source file(s) in the list, the most likely culprit is the reason #1 above.  You can further investigate using [these instructions](https://github.com/vadimcn/vscode-lldb/wiki/How-can-I-tell-if-a-binary-was-compiled-with-debug-symbols%3F).

Otherwise, compare path prefix of the source files to their actual location.  This will give you an idea of what needs to be entered into the path mapping.


See also: [LLDB troubleshooting](https://lldb.llvm.org/use/troubleshooting.html) 
