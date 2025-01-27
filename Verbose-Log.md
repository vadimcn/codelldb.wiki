How to capture a verbose log:
- Add `"lldb.verboseLogging": true` setting to your [workspace configuration](https://github.com/vadimcn/codelldb/blob/master/MANUAL.md#workspace-settings).
- Reproduce the problem,
- Switch to the VS Code **Output/LLDB** panel:
  <p align="center">
  <img src="https://user-images.githubusercontent.com/3203809/197416740-203b922e-a28b-4754-a708-1f2c081ef9af.png" width="75%">
  </p>
- Copy the log text (`Ctrl+A`, `Ctrl+C`) and paste it into the bug report, ensuring it's surrounded by &lt;pre&gt; and &lt;/pre&gt; tags to preserve formatting:

```
<details><summary>Verbose log</summary><pre>
Log text
</pre></details>
```