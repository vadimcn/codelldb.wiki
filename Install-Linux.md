On Debian-derived distros (e.g. Ubuntu): 
* Run `apt search python-lldb`.  This will display a list of available versions.
* Run `sudo apt install python-lldb-X.Y`, where `X.Y` is the version you are installing (usually the latest).

See [this page](http://lldb.llvm.org/download.html) for installing nightlies.

Because LLDB executable is versioned, such as `lldb-5.0`, CodeLLDB will try to guess the correct one.  If this fails, you may need to provide executable name via [Workspace Configuration](MANUAL.md#workspace-configuration).