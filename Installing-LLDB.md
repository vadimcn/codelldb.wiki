## Linux
On Debian-derived distros (e.g. Ubuntu), run `sudo apt-get install python-lldb-x.y`, where x.y is the LLDB version.<br>
See [this page](http://lldb.llvm.org/download.html) for installing nightlies.

Some distros install LLDB with a versioned name, e.g. `lldb-4.0`.  In this case you will need to
configure LLDB executable name via [Workspace Configuration](MANUAL.md#workspace-configuration).

## MacOS
- [Download](https://developer.apple.com/xcode/download/) and install XCode.
- Install XCode Command Line Tools by running `xcode-select --install`

## Windows
- [Download](https://github.com/vadimcn/llvm/releases/tag/r308926) and install LLVM for Windows. Note: 64-bit LLVM is **not recommended**, because the 64-bit LLDB has serious bugs.
- [Download](https://www.python.org/downloads/windows/) and install Python 3.5.x. If you've
installed the 64-bit LLVM (**not recommended**), you will need a 64-bit Python as well.
- Make sure that both LLDB and Python install directories are on your PATH. LLDB will not start if it cannot find python35.dll!

At the moment, LLDB works pretty well with DWARF debug info used by GNU toolchains, however support of Microsoft PDB format is rather poor (source locations only).  This will hopefully improve with time.