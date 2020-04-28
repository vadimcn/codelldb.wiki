
## Known to work
#### Python.org distributions (recommended)
Download and install the latest **64-bit** release of Python 3 from [python.org Windows Downloads page](https://www.python.org/downloads/windows/).  CodeLLDB will detect and start using it automatically.

For a minimalist setup, you can also use the "Embeddable Python" package, however in this case automatic detection will not work, so you will need to specify path to python3.dll via `lldb.libpython` configuration setting.

Please note that due to a bug, Python 3.8.0 is not compatible with CodeLLDB.  The issue was corrected in Python 3.8.1.

#### Anaconda
Anaconda distribution will work with CodeLLDB as long as the `PYTHONHOME` environment variable is configured to point to Anaconda installation (via `"lldb.adapterEnv": { "PYTHONHOME": "<Anaconda path>" }`).


## Will not work
#### MSys/MinGW python
MSys Python does not provide the requisite python3.dll library.

#### Windows Store Python
Windows Store Python get installed in a restricted sandbox and cannot be used by external software.
