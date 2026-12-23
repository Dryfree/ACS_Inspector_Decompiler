# ACS Inspector / Decompiler

**Decompiler for compiled ACS ACC/GDCC object files (`.o`) with reconstruction of program structure, types, and semantic variable names.**

- **Main file:** `ACS_Inspector_Decompiler.py`
- **Interface:** Python / Tkinter; CLI is also available

## Contents

1. [Purpose and General Operating Principles](#purpose-and-general-operating-principles)
2. [Features](#features)
3. [System Requirements](#system-requirements)
4. [Installation and First Launch](#installation-and-first-launch)
5. [ACC Databases and Engine Profiles](#acc-databases-and-engine-profiles)
6. [Working with the Graphical Interface](#working-with-the-graphical-interface)
7. [Working from the Command Line](#working-from-the-command-line)
8. [Exported Results](#exported-results)
9. [Name and Type Recovery](#name-and-type-recovery)
10. [Accuracy, Limitations, and Safe Interpretation of Results](#accuracy-limitations-and-safe-interpretation-of-results)
11. [Troubleshooting](#troubleshooting)
12. [Data Structure Next to the Application](#data-structure-next-to-the-application)

---

## Features

### Object File and P-code Analysis

- Reading compiled ACS `.o` files.
- Parsing scripts, functions, arguments, local slots, arrays, MAPVAR/MAPARRAY, and other available object data.
- P-code disassembly with offsets and operands.
- Generating object metadata and diagnostic reports.
- Control-flow graph, branch, value-merge point, and data-flow analysis.

### Program Structure Recovery

- Recovering expressions and standard constructs such as `if`, `else`, `while`, `for`, and `switch` wherever the P-code provides sufficient evidence.
- Attempting to recover `break`, `continue`, early `return`, and conditional loop exits.
- Conservative handling of ambiguous jumps: if a structure cannot be proven, the decompiler must not present a guess as verified source code.

### Variable and Name Analysis

- Suggesting semantic names for arguments, local variables, and MAPVAR based on their usage context.
- Using standard API contracts, actor properties, selectors, bit masks, string functions, mathematical operations, and value flows.
- Passing semantic roles between functions through arguments and return values.
- A report with the suggested variable name, confidence level, and explanation of the supporting evidence.
- Exporting a map of suggested names to JSON; a user-provided JSON map can also be loaded separately.
- An option to disable automatic renaming.

Names are **semantic hints**, not guaranteed original identifiers from the source code.

### Numeric Types and Fixed

The analyzer distinguishes integer values, enums/selectors, boolean contexts, angles, and 16.16 Fixed where this is supported by the value's origin, P-code, usage context, or API contract.

Diagnostic data is available for numeric literals and possible Fixed candidates. A Fixed candidate is a warning to review, not automatic authorization to convert a value.

### API and Engine Profiles

- Shared **UZDoom / standard Zandronum** profile.
- Separate, isolated **Q-Zandronum** profile.
- Separate **GDCC** database for compiler data and related analysis.

### Graphical Interface and Multiple Object Files

The GUI contains ACS, P-code Disassembly, Metadata / Diagnostics, Variable Analysis, Warnings, and ACC Database tabs. It supports viewing a single object, exporting results, loading a JSON name map, and using a separate workspace for multiple ACS `.o` files with correlation functionality. Correlation is an additional step. Decompiling a single object remains available independently.

## System Requirements

- Python **3.12 or later**.
- **Tkinter is required only for the graphical interface.**
- Internet access is required to update databases from official repositories. Local updates from ZIP archives do not require network access.
- Place the application in a directory with write access: local databases, the cache, and update source settings are saved next to the executable file.

### Standalone Windows Version

- Windows 10 or later (x64).
- Internet access is required to update from official repositories; alternatively, local source ZIP archives can be used.

No external Python packages installed through `pip` are required for normal operation: the application uses the Python standard library. Tkinter is required only for the GUI.

## Installation and First Launch

1. Extract the archive into a separate folder.
2. The main application file is `ACS_Inspector_Decompiler.py`.
3. To launch the graphical user interface (GUI), run:

   ```
   py ACS_Inspector_Decompiler.py
   ```

4. To launch the command-line interface (CLI), open a terminal in the application folder and run:

   ```
   py ACS_Inspector_Decompiler.py --help
   ```

   This command displays the available modes and parameters.

5. Before the first analysis, the databases must be installed.

   This can be done in the GUI using the library update buttons: **Update from repositories** or **Update libraries from folder**.

   Or from the CLI:

   **Update from repositories**
   ```
   py ACS_Inspector_Decompiler.py --mode update-db
   ```

   **Local update from ZIP archives:**

   Place all four archives (`acc-master.zip`, `zandronum-master.zip`, `Q-Zandronum-master.zip`, `GDCC-master.zip`) in one directory and specify its path:

   ```
   py ACS_Inspector_Decompiler.py --mode update-db --source-dir "Path to the folder containing the archives"
   ```

   A detailed description of the update options is provided in the "Working from the Command Line" section.

## ACC Databases and Engine Profiles

### UZDoom / Standard Zandronum

The shared profile uses the database in:

```text
ACC_Database/UZDoom/
```

It is intended for the standard ACC-compatible UZDoom and Zandronum paths. The set of definitions may differ for a particular fork version; check the ACC Database report and warnings about missing API/ABI descriptions.

### Q-Zandronum

Q-Zandronum uses a separate directory:

```text
ACC_Database/Q_Zandr_Database/
```

Select the Q-Zandronum profile first and make sure its separate database is loaded. Do not replace its contents with the standard UZDoom database: keeping the profiles isolated prevents incompatible definitions from being mixed.

### GDCC

GDCC data is stored separately:

```text
GDCC_Database/
```

The repository update button downloads GDCC sources and converts the required data into local JSON tables for Compiler, ACS_Front, and C_Front. Some GDCC checks require a complete and successfully validated database. Missing required data must remain visible as a diagnostic state.

## Working with the Graphical Interface

1. Launch the script without arguments.
2. Click **"Update libraries from repositories"** or **"Update libraries from folder"** if the databases have not yet been installed or need to be updated.
3. Select the **UZDoom / Zandronum** or **Q-Zandronum** profile.
4. Click **"Open ACS .o"** and select a compiled object file.
5. Review the results in the tabs:
   - **ACS** — reconstructed pseudo-ACS;
   - **P-code Disassembly** — object file instructions;
   - **Metadata / Diagnostics** — headers, tables, and object information;
   - **Variable Analysis** — suggested names and supporting evidence;
   - **Warnings** — items requiring manual review;
   - **ACC Database** — the API/special-call descriptions actually loaded.
6. The **"Save ACS"** button saves only the `.acs` result.
7. The **"Save all data"** button creates a folder containing seven files:

   ```text
   <object_file_name>/
     ACS_Decompiled.acs
     P-code.txt
     Metadata.txt
     Variable_Analysis.txt
     Warnings.txt
     ACC_Database.txt
     Numeric_Provenance.json
   ```

### JSON Name Maps

- **"Export name suggestions JSON"** saves the suggested names, confidence levels, and related evidence.
- **"Load name map JSON"** applies names explicitly selected by the user. The manual map takes precedence over automatic suggestions.
- Keep the original exported map separately before editing it manually.

### Multiple Object Files and Correlation

ACS Inspector Decompiler supports loading multiple ACS `.o` files into a separate workspace for cross-object analysis.
Correlation analyzes dependencies between objects, matches function and library imports and exports, and identifies additional potential relationships based on structural and semantic indicators.
Confirmed cross-object relationships make it possible to pass additional semantic information between objects, improving the recovery of function arguments, types, and other program characteristics.
The workspace allows you to review correlation results, examine suggested relationships, and export ACS or the complete session data.
Correlation is an optional feature and is not required to decompile a single `.o` file.

## Working from the Command Line

If the script is launched without arguments and without a selected mode, the application opens the GUI, which requires Tkinter.

### General Format and Help

General command format:

```
py ACS_Inspector_Decompiler.py [options] input.o
```

On Linux/macOS, `python3` or `python` is usually used instead of `py`.

Display the complete list of modes and parameters:

```
py ACS_Inspector_Decompiler.py --help
```

Display separate help for the Q-Zandronum profile:

```
py ACS_Inspector_Decompiler.py --help-qz
```

The help language can be specified explicitly:

```
py ACS_Inspector_Decompiler.py --help --language ru
py ACS_Inspector_Decompiler.py --help --language en
py ACS_Inspector_Decompiler.py --help-qz --language ru
py ACS_Inspector_Decompiler.py --help-qz --language en
```

If a single `.o` is provided without `--mode`, the `disasm` mode is selected. Standard analysis modes accept one object file; `correlate` works with multiple `.o` files and/or directories.

General output parameters:

- `-o FILE` or `--output FILE` — write the text output of a single mode to a file.
- `--output-dir DIR` — specify the results directory for the `correlate` mode only.

### CLI Modes

| Mode | Purpose | Input data |
|---|---|---|
| `acs` | Generate reconstructed ACS | One `.o` |
| `all` | Save the complete set of analysis results for one object file | One `.o` |
| `disasm` | P-code disassembly; default mode | One `.o` |
| `meta` | Object metadata and diagnostics | One `.o` |
| `vars` | Variable name and semantic role analysis | One `.o` |
| `warnings` | Warnings and items requiring manual review | One `.o` |
| `accdb` | Report on the selected ACC database | `.o` optional |
| `cfg` | Text report of the control-flow graph | One `.o` |
| `correlate` | Cross-object correlation | At least two `.o` files; directories can also be provided |
| `update-db` | Update the standard ACC, Q-Zandronum, and GDCC databases | Not required |
| `gdcc-db-audit` | Audit dependencies of the installed GDCC database | Not required |

### Saving All Results for One Object File

The `all` mode performs a complete analysis of one ACS object file and saves all available results into a separate directory.

```
py ACS_Inspector_Decompiler.py --mode all input.o
```

By default, the `input_ACS_Data` directory (named after the input `.o` file) is created in the current working directory. To specify a different directory, use `--output-dir`:

```
py ACS_Inspector_Decompiler.py --mode all input.o --output-dir ACS_Results
```

For Q-Zandronum, add `--profile qz`; the same profile will be used for all reports:

```
py ACS_Inspector_Decompiler.py --mode all --profile qz input.o --output-dir QZ_Results
```

The directory will contain:

```text
ACS_Decompiled.acs
P-code.txt
Metadata.txt
Variable_Analysis.txt
Warnings.txt
ACC_Database.txt
Numeric_Provenance.json
```

If the directory already exists, files with the same names will be overwritten. For `all`, use `--output-dir` rather than `-o`, because multiple files are created.

### Selecting an ACC Profile: Standard or Q-Zandronum

The `--profile` parameter selects the ACC database for all ACS analysis modes: `acs`, `pseudo`, `disasm`, `meta`, `vars`, `warnings`, `accdb`, `cfg`, and `correlate`.

- The shared UZDoom / standard Zandronum profile is used by default.
- `--profile qz` selects the separate Q-Zandronum database in `ACC_Database/Q_Zandr_Database/`.

Examples for the standard profile and Q-Zandronum:

Standard profile:
```
py ACS_Inspector_Decompiler.py --mode acs input.o -o output.acs
py ACS_Inspector_Decompiler.py --mode warnings input.o -o Warnings.txt
py ACS_Inspector_Decompiler.py --mode correlate A.o B.o
```
Q-Zandronum:

```
py ACS_Inspector_Decompiler.py --mode acs --profile qz input.o -o output_qz.acs
py ACS_Inspector_Decompiler.py --mode warnings --profile qz input.o -o Warnings_QZ.txt
py ACS_Inspector_Decompiler.py --mode correlate --profile qz A.o B.o
```

With `--profile qz`, the standard database is neither merged in nor used as a fallback. If the separate QZ database is missing or cannot be loaded, the CLI exits with an error. Install or update the databases first using `--mode update-db` or through the GUI.

`--profile qz` cannot be used with `--mode update-db` (this mode updates all profiles) or `--mode gdcc-db-audit` (which audits the separate GDCC Database).

### Decompilation and Separate Reports

Decompile an object file and save the reconstructed ACS:

```
py ACS_Inspector_Decompiler.py --mode acs input.o -o output.acs
```

Disassemble P-code:

```
py ACS_Inspector_Decompiler.py --mode disasm input.o -o P-code.txt
```

Analyze variables. The report language can be overridden independently of the system language:

```
py ACS_Inspector_Decompiler.py --mode vars --language ru input.o -o Variable_Analysis_RU.txt
py ACS_Inspector_Decompiler.py --mode vars --language en input.o -o Variable_Analysis_EN.txt
```

Get warnings and metadata:

```
py ACS_Inspector_Decompiler.py --mode warnings input.o -o Warnings.txt
py ACS_Inspector_Decompiler.py --mode meta input.o -o Metadata.txt
```

Create a text report of the program's control-flow graph:

```
py ACS_Inspector_Decompiler.py --mode cfg input.o -o CFG.txt
```

### Cross-Object Correlation

`correlate` accepts multiple `.o` files directly or through directories. Directories are searched recursively; only files with the `.o` extension are selected. At least two existing ACS object files (`.o`) must be provided to perform correlation.

Using individual files:

```
py ACS_Inspector_Decompiler.py --mode correlate A.o B.o C.o
```

Using a directory containing object files:

```
py ACS_Inspector_Decompiler.py --mode correlate "PATH_TO_DIRECTORY"
```

By default, results are written to `ACS_MultiObject_Correlation/` in the current working directory. Another directory can be specified with `--output-dir`:

```
py ACS_Inspector_Decompiler.py --mode correlate --profile qz A.o B.o --output-dir "PATH_TO_RESULTS_FOLDER"
```

The following files are created in the report root, among others:

- `Correlation_Candidates.txt` — table of potential cross-object matches;
- `Merged_Workspace_Index.txt` — merged workspace index;
- `Correlation_Summary.json` — machine-readable correlation summary;
- `Rejected_Candidates.txt` — candidates rejected by the analyzer.

A separate subfolder is created for each object file, containing ACS, disassembly, metadata, variable analysis, warnings, and a correlation report. If no confirmed cross-object relationships are found, this is not considered an error: local results are still generated.

`--output-dir` is used only with `--mode correlate`. The `-o` parameter and single-object exports (`--export-*`) cannot be combined with `correlate`; use `--output-dir` for this mode.

### Updating Databases from Repositories

Update all databases from the official repositories:

```
py ACS_Inspector_Decompiler.py --mode update-db
```

`update-db` updates the shared UZDoom ACC / standard Zandronum profile, the separate Q-Zandronum Database, and the GDCC Database. This mode does not accept input `.o` files and does not use `--profile`.

If local ZIP sources were selected previously, a regular `--mode update-db` run reuses them. To explicitly switch to the official repositories and save this choice for subsequent runs, use:

```
py ACS_Inspector_Decompiler.py --mode update-db --online
```

`--online` cannot be combined with local ZIP source parameters.

### Local Updates from ZIP Archives

Local updates require four ZIP archives with these exact names:

```
acc-master.zip
zandronum-master.zip
Q-Zandronum-master.zip
GDCC-master.zip
```

Place all four archives in one existing directory and specify it using `--source-dir`:

```
py ACS_Inspector_Decompiler.py --mode update-db --source-dir "PATH_TO_FOLDER_CONTAINING_ARCHIVES"
```

`--sources-dir` is an alias for `--source-dir`.

Instead of specifying a shared directory, each archive can be specified separately. Each parameter accepts either a direct path to the ZIP file or a path to the directory containing the archive with the expected name:

```
py ACS_Inspector_Decompiler.py --mode update-db ^
  --uzdoom-acc-source-dir "PATH_TO_acc-master.zip" ^
  --zandronum-source-dir "PATH_TO_zandronum-master.zip" ^
  --qz-source-dir "PATH_TO_Q-Zandronum-master.zip" ^
  --gdcc-source-dir "PATH_TO_GDCC-master.zip"
```

Parameter names and available aliases:

| Parameter | Aliases | Expected archive |
|---|---|---|
| `--uzdoom-acc-source-dir` | `--uzdoom-source-dir`, `--acc-source-dir` | `acc-master.zip` |
| `--zandronum-source-dir` | None | `zandronum-master.zip` |
| `--qz-source-dir` | `--qzandronum-source-dir` | `Q-Zandronum-master.zip` |
| `--gdcc-source-dir` | None | `GDCC-master.zip` |

`--source-dir` can be combined with individual parameters: individually specified archives replace the corresponding archives from the shared directory. All four archives must be found in any case.

The archives are automatically extracted into a temporary directory, and the required source files are checked. The temporary files are deleted after the update. The local mode does not access the network.

The selected local sources are saved in `Database_Update_Sources.json` next to the application. On the next `--mode update-db` run, the program reuses these archives without network requests. If the ZIP files have been moved or deleted, the update stops with an error; it does not automatically switch to the Internet. To select new archives, specify `--source-dir` or the individual parameters again. To return to the repositories, use `--online`.

All local source selection parameters are available only with `--mode update-db`.

### Additional Analysis and Export Parameters

**Name maps and variables:**

- `--symbols FILE.json` — load a user-provided JSON name map. The root JSON element must be an object.
- `--export-symbols FILE.json` — export automatically suggested names and their confidence levels.
- `--no-infer-names` — disable automatic renaming of local variables and arguments.
- `--library-name NAME` — explicitly set the library name for an object file with the `ALIB` marker.

Examples:

```
py ACS_Inspector_Decompiler.py --mode acs input.o --symbols symbols.json -o output.acs
py ACS_Inspector_Decompiler.py --mode vars input.o --export-symbols suggested_symbols.json -o Variables.txt
py ACS_Inspector_Decompiler.py --mode acs input.o --no-infer-names -o output_without_inferred_names.acs
py ACS_Inspector_Decompiler.py --mode acs input.o --library-name "MyLibrary" -o output.acs
```

**Control-flow graph:**

- `--export-cfg-json FILE.json` — export the object's control-flow graph and branch merge points to JSON.
- `--export-cfg-dot FILE.dot` — export the control-flow graph of the selected region in Graphviz DOT format.
- `--cfg-region NAME` — specify the name of the script or function for `--export-cfg-dot`. This parameter is required together with `--export-cfg-dot` and cannot be used on its own.

```
py ACS_Inspector_Decompiler.py --mode cfg input.o --export-cfg-json CFG.json -o CFG.txt
py ACS_Inspector_Decompiler.py input.o --export-cfg-dot Region.dot --cfg-region "ExampleRegion"
```

**Numeric semantics and Fixed:**

- `--export-numeric-json FILE.json` — export numeric constant provenance, typed information, and diagnostics.
- `--export-fixed-candidates-json FILE.json` — export a list of possible 16.16 Fixed literals.
- `--export-fixed-assessment-json FILE.json` — export a diagnostic assessment of Fixed candidates taking the already established numeric semantics into account.

All three parameters require an input `.o` file:

```
py ACS_Inspector_Decompiler.py --mode acs input.o --export-numeric-json Numeric_Provenance.json -o output.acs
py ACS_Inspector_Decompiler.py --mode vars input.o --export-fixed-candidates-json Fixed_Candidates.json -o Variables.txt
py ACS_Inspector_Decompiler.py --mode acs input.o --export-fixed-assessment-json Fixed_Assessment.json -o output.acs
```

**ACC database:**

- `--export-acc-db FILE.json` — export the selected ACC database to JSON.
- `--mode accdb` — output a text report about the selected ACC database; an input `.o` file is optional.

```
py ACS_Inspector_Decompiler.py --mode accdb -o ACC_Database.txt --export-acc-db ACC_Database.json
py ACS_Inspector_Decompiler.py --mode accdb --profile qz -o QZ_ACC_Database.txt --export-acc-db QZ_ACC_Database.json
```

### GDCC Audit and Synthetic Tests

Audit dependencies of the installed GDCC database:

```
py ACS_Inspector_Decompiler.py --mode gdcc-db-audit
```

The result can be saved using `-o`:

```
py ACS_Inspector_Decompiler.py --mode gdcc-db-audit -o GDCC_Database_Audit.json
```

Run the built-in synthetic tests:

```
py ACS_Inspector_Decompiler.py --self-test
```

The test run generates `ACS_Inspector_Decompiler_self_test_report.txt` next to the application.

### CLI Language

By default, the CLI uses Russian only on Windows when the Windows display language is Russian. On Windows with any other display language, as well as on Linux and macOS, English is used. The explicit `--language` parameter overrides automatic selection:

```
py ACS_Inspector_Decompiler.py --mode vars --language ru input.o
py ACS_Inspector_Decompiler.py --mode vars --language en input.o
```

### Parameter Compatibility and Limitations

- `--profile qz` applies to the `acs`, `all`, `disasm`, `meta`, `vars`, `warnings`, `accdb`, `cfg`, and `correlate` modes; it is incompatible with `update-db` and `gdcc-db-audit`.
- `--source-dir`, `--sources-dir`, individual `--*-source-dir` parameters, and `--online` are available only with `--mode update-db`.
- `--online` cannot be combined with local ZIP source parameters.
- `--output-dir` is used with `--mode all` and `--mode correlate`; it is not used by other modes.
- `-o` and single-object exports cannot be combined with `--mode correlate`; use `--output-dir`.
- `--mode correlate` requires at least two object files after the specified directories have been expanded.
- `--export-cfg-dot` requires `--cfg-region`; `--cfg-region` without `--export-cfg-dot` is not meaningful and will be rejected.
- `--export-numeric-json`, `--export-fixed-candidates-json`, and `--export-fixed-assessment-json` require an input `.o` file.
- `--mode update-db` does not accept `.o`, `-o`, or object analysis exports.
- `--help`, `--help-qz`, and `--self-test` do not require an input `.o` file.

## Exported Results

| File / mode | Contents |
|---|---|
| `ACS_Decompiled.acs` | Reconstructed ACS source text |
| `P-code.txt` | Object file disassembly |
| `Metadata.txt` | Metadata and diagnostics |
| `Variable_Analysis.txt` | Suggested names, confidence levels, and rationale |
| `Warnings.txt` | Diagnostics and items requiring manual review |
| `ACC_Database.txt` | Information about the loaded API/special-call database |
| `Numeric_Provenance.json` | Numeric semantics provenance and literal diagnostics |
| `symbols.json` | Exported map of suggested names |
| `CFG.json` / `.dot` | Control-flow graph and merge points |

## Name and Type Recovery

### Reading Variable Analysis

The report lists variables by scope and shows the suggested name, confidence level, and explanation. The more specific the evidence, the more useful the suggested name. For example, a `GetActorAngle` result may support an angle-related role; using a value in `GetActorProperty` with `APROP_Health` may support a health-related role; passing a value to an API with a known argument type may support the corresponding contract type.

If the evidence is insufficient, a variable may remain `local_N`, `argN`, or receive a neutral name. This is preferable to assigning a convincing-sounding but unsupported name. The report uses the following guidelines: high confidence starts at 0.90, medium confidence at 0.75; specific scores should be read together with the explanation of the supporting evidence.

### Numeric Provenance

`Numeric_Provenance.json` links numeric literals to type sources and diagnostics. If you suspect an incorrect Fixed conversion, check:

1. the original P-code and instruction offset;
2. the value's provenance and all reaching value paths;
3. API argument/return types;
4. subsequent arithmetic operations and the consumer of the result;
5. the warning in the ACS output and the corresponding JSON entry.

Do not treat the presence of a Fixed warning as proof that a literal must be Fixed. Likewise, the absence of a warning does not replace checking the semantics of critical code.

## Accuracy, Limitations, and Safe Interpretation of Results

- **Names are not original symbols.** In most cases, they are reconstructed semantic roles.
- **Decompilation does not restore lost comments or formatting.** Not every decision made by the original author can be inferred from bytecode.
- **The control-flow graph may be ambiguous.** Some jumps or regions may require manual review.
- **ACS types cannot always be distinguished unambiguously from `.o`.** `int`/`bool`, enum, angle, and Fixed may require joint analysis of multiple sources.
- **Fixed candidates are not automatic type assignments.** For ambiguous constants, use Numeric Provenance and the original P-code.
- **The radix used to write a number in the source cannot be recovered.** If the compiler retained only the numeric value, the original decimal/hexadecimal notation cannot be determined reliably.
- **The library name may be a placeholder.** The `ALIB` marker does not guarantee that the original `#library` text is stored in the object file.
- **Compiler detection and profile selection.** ACS Inspector / Decompiler automatically detects which compiler was used to build the object file and uses the corresponding data. Q-Zandronum has a separate profile that must be selected manually.
- **GDCC support depends on the completeness and compatibility of the installed GDCC database.** The presence of individual GDCC code paths does not mean that every GDCC variant has been fully tested. GDCC format support is experimental.

## Troubleshooting

### GUI Does Not Launch Because `tkinter` Is Missing

Install a Python distribution that includes Tkinter. On some Linux distributions, the Tk GUI library is installed separately from base Python. CLI modes (`--mode ...` with an input file or `--mode update-db`) work without Tkinter; without arguments, the script attempts to open the GUI and therefore requires Tkinter.

### Some ACC Functions or Constants Are Not Recognized

Check the selected profile and the ACC Database tab. Click **"Update libraries from repositories"** or **"Update libraries from folder"** and select the required repositories (`acc-master.zip`; `zandronum-master.zip`; `Q-Zandronum-master.zip`; `GDCC-master.zip`).

### A Q-Zandronum Object Is Analyzed as Standard ACC

In the GUI, select the Q-Zandronum profile. In the CLI, add `--profile qz` to the analysis command, for example: `py ACS_Inspector_Decompiler.py --mode acs --profile qz input.o -o output.acs`. Make sure the separate `ACC_Database/Q_Zandr_Database` is installed. Do not copy the standard UZDoom database there as a replacement.

### The `#library` Name Does Not Match the Project

If the name was automatically obtained from the file name, it is a placeholder. Check LOADACS/lump and specify the correct name using a GUI symbol map or `--library-name`.

### A Variable Was Assigned `local_N` or a Neutral Name

This means the available information was insufficient to safely infer a more specific role. Review all uses of the variable, its arguments/return values, P-code, and Variable Analysis. Do not add a heuristic based only on the name of a specific project or function: a new rule should apply to general ACS patterns.

### A Number Is Unexpectedly Displayed as Fixed

Check the Numeric Provenance JSON, the P-code offset, and the value's provenance path. Compare them with API contracts and adjacent operations.

## Data Structure Next to the Application

After the databases are updated, the following directories should appear next to the main Python file:

```text
ACS_Inspector_Decompiler.py
ACC_Database/
  UZDoom/
  Q_Zandr_Database/
GDCC_Database/
Database_Update_Sources.json
```

`Database_Update_Sources.json` stores the selected update source (local ZIP archives or official repositories) and the paths to the selected local archives. Local updates also save information about source snapshot identifiers in the database manifests. The contents of the databases are generated by updating the corresponding sources and may change independently of the Python script version.

---
