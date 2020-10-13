### What is an adapter?  
A debugger VSCode extension typically consists of two parts:
- the extension per se, which is hosted in VSCode itself and provides configuration settings, user interface, etc, and
- the debug adapter, which is responsible for controlling debug sessions and communication with VSCode via the Debug Adapter Protocol (DAP).  Debug adapters typically run as a separate process and sometimes can be merged into the debugger itself.

When talking about "classic", "native" or "bundled" adapter, I am referring to the latter component.

### Classic adapter
This is the original implementation of CodeLLDB, based on a Python script running inside locally-installed LLDB that provided the glue between LLDB API and VS Code.

While this approach worked well enough, it had some problems:
- I could never be sure about which version of LLDB is installed on the machine; this makes bug investigation challenging,
- LLDB is often not installed by default even on Linux, let alone MacOS or Windows,
- As I added more features, the performance of Python scripts was becoming unsatisfactory,
- As code size grew, it became apparent that the absence of static type checking is having a negative effect on stability.

So I decided to create...

### Native adapter
For "native" adapter, most of Python code had been re-written in Rust.  It still uses LLDB debug engine in the form of liblldb shared library, which is bundled with the extension.

Native adapter still has the ability to use alternate installations of lldb by dynamically loading their liblldb.  Note, however, that such configurations are not well tested.

### Bundled adapter
"Bundled" adapter is the intermediate step between the two above: it uses "classic" Python scripts running on top of
the bundled LLDB.