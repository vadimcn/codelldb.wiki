So, you want to create custom data formatters for your favorite library or a programming language?

Here's how I would recommend going about it:

- Familiarize yourself with the [options LLDB provides](https://lldb.llvm.org/use/variable.html).
- Decide what level of customization your data types require.  For many types, declarative [type summary strings](https://lldb.llvm.org/use/variable.html#type-summary) and [type filters](https://lldb.llvm.org/use/variable.html#filters) are quite adequate.   
If this fits you needs:
  - Create a file containing LLDB commands that create your customizations.
  - Load it via `command source <file path>` command, which you can add to `initCommands` property in launch.json, or to `lldb.launch.initCommands` configuration property in workspace or global settings.  
  For example, `"initCommands": ["command source '${workspaceFolder}/my_type_formatters'"]`.
  - Examples of declarative type summaries: [[1]](https://github.com/llvm/llvm-project/blob/main/lldb/examples/summaries/essentials), [[2]](https://github.com/llvm/llvm-project/tree/main/lldb/examples/summaries/lldb).
- Otherwise, you'll need to do some [Python scripting](https://lldb.llvm.org/use/python-reference.html):
  - Create a new Python module containing:
    - Functions for [scripted summaries](https://lldb.llvm.org/use/variable.html#python-scripting),
    - Classes implementing the [synthetic children provider interface](https://lldb.llvm.org/use/variable.html#synthetic-children),
    - `__lldb_init_module(debugger, internal_dict)` function, that will be called by LLDB upon importing the module.  
      Here, you will need to:
      - [Create](https://lldb.llvm.org/python_api/lldb.SBDebugger.html#lldb.SBDebugger.CreateCategory) a [type category](https://lldb.llvm.org/python_api/lldb.SBTypeCategory.html) object, which serves as a container of individual type formatters and allows turning them on or off all at the same time.
      - [Register](https://lldb.llvm.org/python_api/lldb.SBTypeCategory.html#lldb.SBTypeCategory.AddTypeSummary) scripted type summaries and synthetic providers.
    - Load it via `command script import <file path>` (see above).
  - Resources:
    - [LLDB Python API](https://lldb.llvm.org/python_api.html).  Specifically you might be interested in these classes:
      - [SBValue](https://lldb.llvm.org/python_api/lldb.SBValue.html), which is how LLDB represents variables and expression evaluation results.
      - [SBType](https://lldb.llvm.org/python_api/lldb.SBType.html), which represents types in your program.
      - [SBTypeNameSpecifier](https://lldb.llvm.org/python_api/lldb.SBTypeNameSpecifier.html), which allows selecting which types a particular summary or synthetic apply to.
    - [Examples of type summaries](https://github.com/llvm/llvm-project/tree/main/lldb/examples/summaries).
    - [Examples of type synthetics](https://github.com/llvm/llvm-project/tree/main/lldb/examples/synthetic),.
