### Debugger does not start

Usually, you'll be able to find more details about CodeLLDB errors in its log, which can be found in the VSCode's OUTPUT panel.  Be sure to switch view to "LLDB" channel.  If this proves unenlightening, try enabling verbose logging by adding `"lldb.verboseLogging": true` into user/workspace settings.

### Debugger does not start, `/lib64/libc.so.6: version 'GLIBC_2.18' not found` message can be seen in the log

This may happen if you are running a Linux distro, which has an glibc older than 2.18.  Currently the only workaround seems to be upgrading the glibc library.  This [guide](https://code.visualstudio.com/docs/remote/linux#_updating-glibc-and-libstdc-on-rhel-centos-6) might be helpful in this task, but please note that you'll need to modify steps to install glibc 2.18, not 2.17.


### Debugger does not stop on breakpoints / breakpoints are grayed-out.

This usually means that the debugger cannot locate debugging symbols for your program.  Here's a few things to check:

- Check whether you are compiling with debug symbols. Most C++ compilers, as well as the Rust compiler, use `-g` flag to enable emission of debug info.  When using a build system, such as CMake or Cargo, make sure you've selected a debug build type.  You can check whether your binary has debug symbols by following [these instructions](https://github.com/vadimcn/vscode-lldb/wiki/How-can-I-tell-if-a-binary-was-compiled-with-debug-symbols%3F).
