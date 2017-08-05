## Linux
On Debian-derived distros (e.g. Ubuntu), run `sudo apt-get install python-lldb-x.y`, where x.y is the LLDB version.<br>
See [this page](http://lldb.llvm.org/download.html) for installing nightlies.

Some distros install LLDB with a versioned name, e.g. `lldb-4.0`.  In this case you will need to
configure LLDB executable name via [Workspace Configuration](MANUAL.md#workspace-configuration).

## MacOS
- [Download](https://developer.apple.com/xcode/download/) and install XCode.
- Install XCode Command Line Tools by running `xcode-select --install`

## Windows
- [Download](https://github.com/vadimcn/llvm/releases/tag/r308926) and install LLVM for Windows.
- [Download](https://www.python.org/downloads/windows/) and install Python 3.5.x. If you've
installed a 64-bit LLVM (not recommended), you will need a 64-bit Python as well.
- Make sure that both LLDB and Python install directories are on the PATH.

At the moment, LLDB's support of Microsoft PDB debug info format is rather poor.  Also,
64-bit Windows LLDB is known to be buggy.<br>
This means that in practice it's only useful for debugging 32-bit binaries produced by GNU
toolchains.  This situation will hopefully improve with time.