### Why use .runsettings

Coverage only counts modules listed in the settings files. This keeps test projects, `winrt.runtime.dll`, and generated code out of the totals, so the percentages reflect our real code and the 80% CI threshold is meaningful. A new module is not measured until you add it.

---

Find your **assembly name** (the `.csproj` name or the `.dll` in `bin/`). Then:

### 1. Visual Studio: `test.runsettings`
Add inside `<ModulePaths><Include>`:
```xml
<ModulePath>.*\\yourmodule\.dll$</ModulePath>
```
(Escape dots: `My.Module` → `my\.module`.)

- Select the file once: **Test → Configure Run Settings → Select Solution Wide runsettings File → `test.runsettings`**. 
- Then **Clean and Build Solutions** 
- Then run **Test → Analyze Code Coverage for All Tests**.

---

### 2. CI: `ci.runsettings`
Append to `<Include>`:
```xml
<Include>[FileSync]*,[Chat]*,[Networking]*,[Cloud]*,[YourModule]*</Include>
```
`line-and-branch-coverage.yml` already uses `--settings CopProject/ci.runsettings`.

---

## Notes
- The test project needs the `coverlet.collector` NuGet package.
- Skipped tests (e.g. missing `COSMOS_KEY`) give 0% coverage.
- Exclude untestable code with `[ExcludeFromCodeCoverage]`.