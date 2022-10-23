- Check whether your issue is already covered here:
  - [Debugger startup problems](Debugger-startup-problems) - if you cannot start debugging at all.
  - [Breakpoints are not getting hit](Breakpoints-are-not-getting-hit).
  - [Debugging problems](Debugging-problems) - other problems that occur during a debugging session.
  - [Notes on Windows support](https://github.com/vadimcn/vscode-lldb/wiki/Windows).

- See if it's already answered in [Discussions](https://github.com/vadimcn/vscode-lldb/discussions).

- Check the log. In many cases you'll find more details about CodeLLDB problems in its log, which can be found in the VSCode's OUTPUT/LLDB panel:  
<p align="center">
  <img src="https://user-images.githubusercontent.com/3203809/197416740-203b922e-a28b-4754-a708-1f2c081ef9af.png" width="75%">
</p>

-  If this proves unenlightening, enable `Lldb: Verbose Logging` in Settings UI (or add `"lldb.verboseLogging": true` into JSON settings file), and try again.

- Try enabling [LLDB log](https://github.com/vadimcn/vscode-lldb/wiki/LLDB-Logging).

- If you think the problem lies in CodeLLDB itself, please [file a bug](https://github.com/vadimcn/vscode-lldb/wiki/Reporting-Bugs).