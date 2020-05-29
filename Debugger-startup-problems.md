Usually, you'll be able to find more details about CodeLLDB errors in its log, which can be found in the VSCode's OUTPUT panel.  Be sure to switch view to "LLDB" channel.  If this proves unenlightening, try enabling verbose logging by adding `"lldb.verboseLogging": true` into user/workspace settings.

### Debugger does not start, `/lib64/libc.so.6: version 'GLIBC_2.18' not found` message can be seen in the log

This may happen if you are running a Linux distro, which has an glibc older than 2.18.  Currently the only workaround seems to be upgrading the glibc library.

Alternatively, you may install LLDB using you distro's package manager, then tell CodeLLDB to use it as a backend as [described here](https://github.com/vadimcn/vscode-lldb/blob/master/MANUAL.md#alternate-lldb-backends).  Of course, this LLDB will likely be old and won't have any Rust support.

### Debugging fails to start with error message: `process launch failed: 'A' packet returned an error: 8`.
This is the catch-all message for LLDB's failure to create the debuggee process.  Some common reasons include:
* The current working directory ("cwd") does not exist or is not accessible by the current user.
* Debugging inside an unprivileged Docker container with disabled [ASLR](https://en.wikipedia.org/wiki/Address_space_layout_randomization).  While disabling ASLR is generally desirable during debugging (because it may cause non-determinism of program execution), doing so may be disallowed by the default container security profile.  Possible solutions:
  - Relax container security profile by starting it with `--security-opt seccomp=unconfined` option.
  - Turn off ASLR disabling by adding `"initCommands": ["set set target.disable-aslr false"]` to your launch configuration.


### Error message: `CodeLLDB requires Python 3.5 or later (64-bit), but looks like it is not installed on this machine.`
Please see [Windows Setup page](Setup-on-Windows).