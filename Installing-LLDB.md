## Linux
On Debian-derived distros (e.g. Ubuntu), run `sudo apt-get install python-lldb-x.y`, where x.y is the LLDB version.<br>
See [this page](http://lldb.llvm.org/download.html) for installing nightlies.

Some distros install LLDB with a versioned name, e.g. `lldb-4.0`.  In this case you will need to
configure LLDB executable name via [Workspace Configuration](MANUAL.md#workspace-configuration).

## MacOS
- [Download](https://developer.apple.com/xcode/download/) and install XCode.
- Install XCode Command Line Tools by running `xcode-select --install`

## Windows
At the moment, Windows port of LLDB is known to work reliably only with 32-bit binaries and DWARF debug info:

- LLDB's support of MSVC .PDB debug info format is incomplete.  Only DWARF debug info works reliably.
- The 64-bit LLDB is very unstable, so I cannot recommend using it.  Unfortunately, 32-bit debuggers are limited to debugging 32-bit processes only.

In practice, the above means that for C++ programs, you'll need to compile with i686 MinGW toolchain (not MSVC!). For Rust you'll need to use i686-pc-windows-gnu.  

*The information above was correct as of mid-2017.  Hopefully Windows support will improve with time.*

### Installation
- [Download](https://github.com/vadimcn/llvm/releases/tag/r313613) and install LLVM for Windows.  (You may also try semi-official LLVM [snapshot builds](https://llvm.org/builds/), though LLDB gets broken from time to time).  
- [Download](https://www.python.org/downloads/windows/) and install Python 3.5.x.  (If you ventured to try the 64-bit LLVM, you will need a 64-bit Python as well).
- Make sure that both LLDB and Python install directories are on your PATH. LLDB will not start unless it can find `python35.dll`!  (Alternatively, you may use [workspace settings](https://github.com/vadimcn/vscode-lldb/blob/master/MANUAL.md#workspace-configuration) to modify PATH for CodeLLDB only).