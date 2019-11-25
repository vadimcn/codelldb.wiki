CodeLLDB bundles platform-specific libraries that it depends upon, with the exception of libpython3.

## Linux

`apt-get install libpython3.6` (or whatever other version you prefer)

Please bear in mind that installing python3.x package does not necessarily install libpython3.x, you need to request that explicitly.

## MacOS
MacOS 10.15 Catalina includes Python 3.  On older versions you will need to install one via [Homebrew](https://brew.sh/) or other package manager.   

## Windows
[Download](https://www.python.org/downloads/windows/) and install a **64-bit** version of Python 3.  
Please note that due to a bug, Python 3.8.0 is not compatible with CodeLLDB.