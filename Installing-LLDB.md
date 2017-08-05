# Linux

On Debian-derived distros (e.g. Ubuntu), run sudo apt-get install python-lldb-x.y, where x.y is the LLDB version.
See this page for installing nightlies.

Note: Some distros install LLDB with a versioned name, e.g. lldb-4.0. In this case you will need to configure LLDB executable name via Workspace Configuration.

# MacOS

Download and install XCode.
Install XCode Command Line Tools by running xcode-select --install

### Note

LLDB is incompatible with Brew or MacPorts-installed Python. If you have one installed on your machine, please read this.

# Windows

Download and install LLVM for Windows.
Download and install Python 3.5.x. If you've installed a 64-bit LLVM (not recommended), you will need a 64-bit Python as well.
Make sure that both LLDB and Python install directories are on the PATH.

### Note

At the moment, LLDB's support of Microsoft PDB debug info format is rather poor. Also, the 64-bit Windows LLDB is known to be buggy.
This means that in practice it's only useful for debugging 32-bit binaries produced by GNU toolchains. This situation will hopefully improve with time.