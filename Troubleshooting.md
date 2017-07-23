These instructions are largely obsolete, because CodeLLDB will now automatically perform LLDB diagnostics the first time you start debugging.  Errors and other diagnostic information will be displayed in the Output: LLDB panel.
You can also run diagnostics manually using "LLDB: Run diagnostics" command.

---

VSCode-lldb depends on a working installation of LLDB on the system.
Here's a set of quick checks you can use to diagnose it.

## Is LLDB on your PATH?
- Launch LLDB in a terminal window by typing `lldb -version`.
- This shuld output LLDB version, e.g. "`lldb-360.1.50`".  Note this for future reference.

## Can LLDB debug anything?
- Launch LLDB and give it some program as a parameter: `lldb debuggee`.
- You should see output similar to the following:
```text
(lldb) target create "debuggee"
Current executable set to 'debuggee' (x86_64).
(lldb)
```
- Type `run`
- Check the output:
```text
(lldb) run
Process 16968 launched: '/Users/vadimcn/tests/debuggee' (x86_64)
Process 16968 exited with status = 255 (0x000000ff)
```

## Is LLDB's Python scripting functional?
- Launch LLDB.
- Type `script import sys, lldb, io`
- Type `script sys.version`.
- Type `script lldb.debugger.GetVersionString()`.
- Your output should look like this (modulo version numbers):
```
(lldb) script import sys, lldb, io
(lldb) script sys.version
'2.7.10 (default, Oct 23 2015, 19:19:21) \n[GCC 4.2.1 Compatible Apple LLVM 7.0.0 (clang-700.0.59.5)]'
(lldb) script lldb.debugger.GetVersionString()
'lldb-360.1.50'
(lldb)
```

### If you see an error like this:
```
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/Applications/Xcode.app/Contents/SharedFrameworks/LLDB.framework/Resources/Python/lldb/__init__.py", line 98, in <module>
    import six
ImportError: No module named six
Traceback (most recent call last):
  File "<string>", line 1, in <module>
NameError: name 'run_one_line' is not defined
...
```
Try `pip install six`.

### ... or like this:
```
Traceback (most recent call last):
  File "<input>", line 1, in <module>
  File "/usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/io.py", line 51, in <module>
    import _io
ImportError: dlopen(/usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_io.so, 2): Symbol not found: __PyCodecInfo_GetIncrementalDecoder
  Referenced from: /usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_io.so
  Expected in: flat namespace
 in /usr/local/Cellar/python/2.7.13/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_io.so
```
This error usually happens on macOS when a newer version of Python is installed via Brew or MacPorts. 
LLDB is build to use the system Python, and mixing it with different versions usually does not end well.
<br>
To fix this problem you'll need to make sure that LLDB finds the system Python (located in `/usr/bin`) first:
- Create a script (e.g. `my_lldb`) with the following contents and mark it as executable (`chmod a+x my_lldb`):
```
#!/bin/sh
export PATH=/usr/bin:$PATH
exec lldb "$@"
```
- Add `"lldb.executable": "/path/to/my_lldb"` in VSCode preferences.


## Let's look at the debug log
Okay, your LLDB seems to be working.  Let's see if vscode-lldb log output brings any clues:

- Add this line to your launch configuration: `"debugServer": 4711,`
```javascript
{
    "name": "Launch",
    "type": "lldb",
    "debugServer": 4711,
    // and so on...
}
```
- Launch vscode-lldb in "Debug Server" mode using the `LLDB: Launch Debug Server` command in
  VSCode command line (accessed via `F1` shortcut).
- This will open integrated VSCode terminal, in which you should see output similar to this:
```
~/.vscode/extensions/vscode-lldb$ lldb -b -O "script import adapter; adapter.main.run_tcp_server()"
(lldb) script import adapter; adapter.main.run_tcp_server()
[09:38:44 main] Server mode on port 4711 (Ctrl-C to stop)
```
- Start debugging your applicaiotn (`F5`). Observe debug output in the integrated terminal:
```
[09:38:49 main] New connection from ('127.0.0.1', 53702)
[09:38:49 debugsession] Imported
[09:38:49 wireprotocol] rx: {"command":"initialize","arguments":{"adapterID":"lldb","pathFormat":"path","linesStartAt1":true,"columnsSt
artAt1":true,"supportsVariableType":true,"supportsVariablePaging":true,"supportsRunInTerminalRequest":true},"type":"request","seq":1}
[09:38:49 debugsession] ### Handling command: initialize
[09:38:49 debugsession] LLDB version: lldb-360.1.50
...
```
- If at any point the debugger stops or does something unexpected, scroll back in the buffer looking
  for Python "tracebacks".  Here's what one might look like:
```
...
Traceback (most recent call last):
  File "./adapter/debugsession.py", line 647, in handle_message
    result = handler(args)
  File "./adapter/debugsession.py", line 437, in DEBUG_variables
    foo += bar
UnboundLocalError: local variable 'foo' referenced before assignment
...
```

## Filing bugs
Swell! So you've found a bug. Now please go and open an issue in the
[GitHub tracker](https://github.com/vadimcn/vscode-lldb/issues).

Please note that errors in steps other than the last one are probably due to problems
with your LLDB installation and not because of vscode-lldb bugs.
