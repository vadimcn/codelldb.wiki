On Debian-derived distros (e.g. Ubuntu): 
* Run `apt search lldb`.  This will display a list of available versions.
* Run `sudo apt install lldb-X.Y`, where `X.Y` is the version you are installing (usually the latest).

See [this page](http://lldb.llvm.org/download.html) for installing nightlies.

LLDB executable name is typically versioned (such as `lldb-5.0`); CodeLLDB will try to guess the correct name.  If this fails, you may need to provide the correct executable name via [Workspace Configuration](MANUAL.md#workspace-configuration).