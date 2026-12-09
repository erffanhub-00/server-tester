# Contributing

Keep changes focused and update both `README.md` and `README_fa.md` when behavior or configuration changes.

Before opening a pull request, run the Pester tests and PSScriptAnalyzer checks used by CI:

```powershell
Invoke-Pester -Path ServerTester.Tests.ps1 -Output Detailed
Invoke-ScriptAnalyzer -Path ServerTester.ps1 -Severity Error
Invoke-ScriptAnalyzer -Path src -Severity Error
```
