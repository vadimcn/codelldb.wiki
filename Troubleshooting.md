- Check the log: in many cases you'll find more details about CodeLLDB problems in its log, which can be found in the VSCode's OUTPUT panel. Be sure to switch view to "LLDB" channel.  
If this proves unenlightening, add `"lldb.verboseLogging": true` into user/workspace settings to enable more detailed logging, and try again.

- Check whether your issue is already covered here:
  - [Debugger startup problems](Debugger-startup-problems) - if you cannot start debugging at all.
  - [Breakpoints are not getting hit](Breakpoints-are-not-getting-hit).
  - [Debugging problems](Debugging-problems) - other problems that occur during a debugging session.
  - [Notes on Windows support](https://github.com/vadimcn/vscode-lldb/wiki/Windows).
- See if it's already answered in [Discussions](https://github.com/vadimcn/vscode-lldb/discussions).
- If you think the problem lies in CodeLLDB itself, please [file a bug](https://github.com/vadimcn/vscode-lldb/wiki/Reporting-Bugs).