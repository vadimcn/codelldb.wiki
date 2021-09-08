### Breakpoints are not getting hit
**Symptom:** Debugger does not stop on breakpoints / breakpoints are grayed-out.

This usually means that the debugger cannot locate debugging symbols for your program.  Here are a few things to check:

- Check whether you are compiling with debug symbols. Most C++ compilers, as well as the Rust compiler, use `-g` flag to enable emission of debug info.  When using a build system, such as CMake or Cargo, make sure you've selected a debug build type.  You can check whether your binary has debug symbols by following [these instructions](https://github.com/vadimcn/vscode-lldb/wiki/How-can-I-tell-if-a-binary-was-compiled-with-debug-symbols%3F).

- If debugging a Rust program, check whether the location of your source files contains symlinks: rustc normalizes source paths embedded in debug info, so the debugger will search for them at non-symlinked location.  To fix this you can add `"sourceMap": {"<original path>: "<symlinked path>"}` to launch conflagration.

- Try to break inside your code and examine source file path that got embedded in debug info:
  - In VSCode Breakpoints view click on '+', then type the name of some function that gets called early on in your code.  If you can't think of anything else, "main" will do.
  - Start debugging.  Once execution breaks, you should see a disassembly view of the `main` function.
  - Look for 'Source location:' in the header.  This will tell you where the debugger thinks the source file is located.  Chances are, that path is be incorrect, but you'll be able to fix it using [sourceMap](https://github.com/vadimcn/vscode-lldb/blob/master/MANUAL.md#source-path-remapping).
  - Beware that there may be more than one 'main' function.  For example, Rust programs typically have two: the runtime entry point and the actual program entry point.   If you saw 'Source location: unknown' in previous step, you have probably stopped at the first one.

### Debugging Swift

**Symptom:** When debugging Swift binaries, local variables are garbled or not shown at all.

See [Swift page](https://github.com/vadimcn/vscode-lldb/wiki/Swift).

### Debugging Electron app plugins
**Symptom:** Electron applications fail to launch under the debugger with an error similar to this:
```
const rc = app.rc = require('../rc')      
TypeError: Cannot set property 'rc' of undefined
```
Electron applications typically consist of several cooperating processes, some of which have specific roles, as configured by environment variables set the main process.  Since VSCode is an Electron application itself, its children, including the debugger and the debuggee will inherit these variables as well, which may cause them to function incorrectly.  The solution is to reset all `ELECTRON_...` variables in the launch configuration: 
```
"env": { 
    "ELECTRON_RUN_AS_NODE": "",
    "ELECTRON_NO_ATTACH_CONSOLE": "",
}
```