On Debian-derived distros (e.g. Ubuntu): 
* Run `apt search lldb`.  This will display a list of available versions.
* Run `sudo apt install lldb-X.Y`, where `X.Y` is the version you are installing (usually the latest).

See [this page](http://lldb.llvm.org/download.html) for installing nightlies.

Notes:
* LLDB executable name is typically versioned (such as `lldb-5.0`); CodeLLDB will try to guess the correct name.  If this fails, you may need to provide the correct executable name via [Workspace Configuration](https://github.com/vadimcn/vscode-lldb/blob/master/MANUAL.md#workspace-configuration).
* There is a known problem with LLDB 5.0 on Ubuntu 16.04, and possibly other Linux'es: if you see an error such as *"process launch failed: unable to locate lldb-server-5.0.0"*, you'll need to `sudo ln -s /usr/bin/lldb-server-5.0 /usr/lib/llvm-5.0/bin/lldb-server-5.0.0`.
* On Fedora, the default LLDB installation may not not include Python bindings.  If diagnostics fail while importing the `lldb` module, you may need to run `sudo dnf install lldb python-lldb`.