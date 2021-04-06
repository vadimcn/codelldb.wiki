There is now a [native Arm64 MacOS build](https://github.com/vadimcn/vscode-lldb/releases/download/v1.6.2-dev.2104060653/codelldb-bootstrap.vsix).  Please test!

<details>
<summary>Old info</summary>
While CodeLLDB currently does not have native support for Arm64 Macs (also known as "Apple Silicon" / M1), here's an interim workaround that will keep you going:

- Download and install the [x86 version](https://github.com/vadimcn/vscode-lldb/releases/download/v1.6.1/codelldb-x86_64-darwin.vsix) of the extension.

- To debug `x86_64-apple-darwin` binaries:
  - Add `"lldb.adapterEnv": { "LLDB_DEBUGSERVER_PATH": "/Library/Apple/usr/libexec/oah/debugserver" }` into workspace configuration.

- To debug `aarch64-apple-darwin` binaries:
  - After installing the extension, [switch to the system liblldb backend](https://github.com/vadimcn/vscode-lldb/blob/master/MANUAL.md#alternate-lldb-backends). Alas, doing so will degrade Rust debugging experience somewhat and you might not be able to see contents of some enum variables.
  - Create a shell script containing this string: `arch -arch arm64e /Applications/Xcode.app/Contents/SharedFrameworks/LLDB.framework/Resources/debugserver "$@"`, and make it executable (`chmod +x <script>`).
  - Add `"lldb.adapterEnv": { "LLDB_DEBUGSERVER_PATH": "<path to the above script>" }` into workspace configuration.
</details>