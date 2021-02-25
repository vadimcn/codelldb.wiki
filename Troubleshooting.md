- Check the log: in many cases you'll find more details about CodeLLDB problems in its log, which can be found in the VSCode's OUTPUT panel. Be sure to switch view to "LLDB" channel.  
If this proves unenlightening, add `"lldb.verboseLogging": true` into user/workspace settings to enable more detailed logging, and try again.

- Check whether your issue is already covered here:
  - [Debugger startup problems](Debugger-startup-problems) - if you cannot start debugging at all.
  - [Debugging problems](Debugging-problems) - for problems that occur during a debugging session.
  - [Running on Arm64 Macs](https://github.com/vadimcn/vscode-lldb/wiki/Running-on-Arm64-Macs).
  - [Notes on Windows support](https://github.com/vadimcn/vscode-lldb/wiki/Notes-on-Windows-support).
- Ask on [codelldb-users](https://groups.google.com/g/codelldb-users) mailing list.
- [File a bug](https://github.com/vadimcn/vscode-lldb/issues/new/choose) (but please see [bug reporting guidelines](https://github.com/vadimcn/vscode-lldb/wiki/Reporting-Bugs) first).