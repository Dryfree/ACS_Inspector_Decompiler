# ACS_Inspector_Decompiler

**A decompiler for compiled ACC ACS object files (`.o`), with reconstruction of program structure, types, and semantic variable names.**

- **Main file:** `ACS_Inspector_Decompiler.py`
- **Interface:** Python / Tkinter; CLI is also available

## Contents

1. [Purpose and General Operating Principles](#purpose-and-general-operating-principles)
2. [Features](#features)
3. [System Requirements](#system-requirements)
4. [Installation and First Launch](#installation-and-first-launch)
5. [ACC Databases and Engine Profiles](#acc-databases-and-engine-profiles)
6. [Working with the Graphical Interface](#working-with-the-graphical-interface)
7. [Command-Line Usage](#command-line-usage)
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
- P-code disassembly with instruction offsets and operands.
- Generation of object metadata and diagnostic reports.
- Analysis of control-flow graphs, branches, value merge points, and data flows.

### Program Structure Reconstruction

- Reconstruction of expressions and standard constructs such as `if`, `else`, `while`, `for`, and `switch` where the P-code provides sufficient evidence.
- Attempts to reconstruct `break`, `continue`, early `return` statements, and conditional loop exits.
- Conservative handling of ambiguous control-flow transitions: if a structure cannot be proven, the decompiler must not present a guess as verified original source code.

### Variable and Name Analysis

- Suggestion of semantic names for arguments, local variables, and MAPVAR based on their usage context.
- Use of standard API contracts, actor properties, selectors, bitmasks, string functions, mathematical operations, and value flows.
- Transfer of semantic roles across functions through arguments and return values.
- Reports containing the proposed name, confidence level, and explanation of the supporting evidence.
- Export of proposed name mappings to JSON; a manually created user JSON map can be loaded separately.
- Option to disable automatic renaming.

Names are **semantic hints**, not guaranteed original identifiers from the source code.

### Numeric Types and Fixed

The analyzer distinguishes integer values, enums/selectors, boolean contexts, angles, and 16.16 Fixed values where this is supported by value provenance, P-code, usage context, or API contracts.

Diagnostic information is available for numeric literals and potential Fixed candidates. A Fixed candidate is a warning that requires verification, not automatic permission to convert a value. In particular, integer operations must not be converted to Fixed merely because a Fixed value is used nearby.

### API and Engine Profiles

- Shared **UZDoom / standard Zandronum** profile.
- Separate, isolated **Q-Zandronum** profile.
- Separate **GDCC** database for compiler data and corresponding analysis.

Q-Zandronum is stored and loaded separately from the shared UZDoom/Zandronum profile; its definitions must not be silently mixed into the standard profile.

### Graphical Interface and Multiple Object Files

The GUI contains ACS, P-code Disassembly, Metadata / Diagnostics, Variable Analysis, Warnings, and ACC Database tabs. It supports opening a single object file, exporting results, loading a JSON name map, and using a separate workspace for multiple ACS `.o` files with a correlation function. Correlation is an additional step; ordinary single-object decompilation remains available independently.

## System Requirements

### Running from Source

- Python **3.12 or newer**.
- The **Tkinter** module must be installed in the Python distribution being used. It is required for the graphical interface; the script also imports Tkinter when launched through the CLI.
- Network access is required to update databases from repositories.
- For portable installations, a directory with write permissions is recommended: the application stores local databases and cache alongside itself.


### Standalone Windows Executable

- Windows 10 or newer (x64).
- Internet connection required for downloading and updating library databases.


No external Python packages installed through `pip` are required for normal operation: the application uses the Python standard library and Tkinter.

## Installation and First Launch

2. Extract the archive into a separate directory.
3. Inside, you will find `ACS_Inspector_Decompiler.py` — the main application file.
4. Run it using the following command:

   ```bash
   python ACS_Inspector_Decompiler.py
   ```

5. On the first launch, open the application and click **"Update libraries from repositories"**. This downloads the available UZDoom ACC, Q-Zandronum, and GDCC databases independently.
6. Select the profile corresponding to the compiler/engine used to build the object file being examined, and open the `.o` file.

## ACC Databases and Engine Profiles

### UZDoom / Standard Zandronum

The shared profile uses the database in the following directory:

```text
ACC_Database/UZDoom/
```

It is intended for the standard ACC-compatible UZDoom path and regular Zandronum. The set of definitions may differ for a particular fork version; check the ACC Database report and warnings about missing API/ABI descriptions.

### Q-Zandronum

Q-Zandronum uses a separate directory:

```text
ACC_Database/Q_Zandr_Database/
```

First, select the Q-Zandronum profile and make sure its separate database is loaded. Do not replace its contents with the standard UZDoom database: profile isolation is necessary to prevent incompatible definitions from being mixed.

### GDCC

GDCC data is stored separately:

```text
GDCC_Database/
```

The repository update button downloads GDCC sources and converts the required data into local JSON tables for Compiler, ACS_Front, and C_Front. Some GDCC checks require a complete and successfully validated database. Missing required data must remain visible as a diagnostic state; do not bypass such checks using fabricated or incomplete tables.

### Importing a Local ACC Database

The CLI can use `--acc-dir` to specify a directory containing ACC sources. The analyzer searches for `zspecial.acs` as well as additional definitions such as `zdefs.acs`, `zwvars.acs`, `zcommon.acs`, and the C/C++ `InternalFunctions[]` table (`symbol.c` or an equivalent file). Pass the ACC repository root or an appropriate include/source directory, not the source files of the mod being examined.

## Working with the Graphical Interface

1. Run the script without arguments.
2. Click **"Update libraries from repositories"** if the databases have not yet been installed or need to be updated.
3. Select either the **UZDoom / Zandronum** or **Q-Zandronum** profile.
4. Click **"Open ACS .o"** and select the compiled object file.
5. Examine the results in the following tabs:

   - **ACS** — reconstructed ACS-like pseudocode;
   - **P-code Disassembly** — object file instructions;
   - **Metadata / Diagnostics** — headers, tables, and object information;
   - **Variable Analysis** — proposed names and supporting evidence;
   - **Warnings** — locations requiring manual review;
   - **ACC Database** — API/special-call descriptions actually loaded.

6. The **"Save ACS"** button saves only the `.acs` result.
7. The **"Save all data"** button creates a directory containing seven files:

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

- **"Export JSON Name Suggestions"** saves proposed names, confidence levels, and associated evidence.
- **"Load JSON Name Map"** applies names explicitly selected by the user. The manual map takes precedence over automatic suggestions.
- Keep a copy of the originally exported map separately before editing it manually.

### Multiple Object Files and Correlation

ACS Inspector Decompiler supports loading multiple ACS `.o` files into a separate workspace for cross-object analysis.
Correlation analyzes dependencies between objects, matches function and library imports/exports, and identifies additional potential relationships using structural and semantic evidence.
Confirmed cross-object relationships allow additional semantic information to be transferred between objects, improving the recovery of function arguments, types and other program characteristics.
The workspace provides access to correlation results, proposed relationships, and export of ACS output or complete session data.
Correlation is optional and is not required for ordinary single-object decompilation.


## Command-Line Usage

General format:

```bash
python ACS_Inspector_Decompiler.py [options] input.o
```

If an `.o` file is specified without `--mode`, the default mode is `disasm`. If the program is launched **without an object file**, the GUI opens.

### Main Modes

| Mode | Purpose |
|---|---|
| `acs` | Generate reconstructed ACS |
| `disasm` | Disassemble P-code (default mode when a file is provided) |
| `meta` | Object metadata and diagnostics |
| `vars` | Variable name and role analysis |
| `warnings` | Warnings and locations requiring manual review |
| `accdb` | Report on the loaded ACC database |
| `cfg` | Control-flow graph report; requires `.o` |
| `gdcc-db-audit` | Audit local GDCC database dependencies |

### Examples

Decompile an object file into ACS:

```bash
python ACS_Inspector_Decompiler.py --mode acs input.o -o output.acs
```

Output disassembly:

```bash
python ACS_Inspector_Decompiler.py --mode disasm input.o -o P-code.txt
```

Generate variable analysis in English:

```bash
python ACS_Inspector_Decompiler.py --mode vars --language en input.o -o Variable_Analysis.txt
```

Generate warnings:

```bash
python ACS_Inspector_Decompiler.py --mode warnings input.o -o Warnings.txt
```

Generate metadata and CFG:

```bash
python ACS_Inspector_Decompiler.py --mode meta input.o -o Metadata.txt
python ACS_Inspector_Decompiler.py --mode cfg input.o -o CFG.txt
```

Export proposed names:

```bash
python ACS_Inspector_Decompiler.py --mode vars input.o --export-symbols symbols.json -o Variable_Analysis.txt
```

Use a manual name map and disable automatic renaming, respectively:

```bash
python ACS_Inspector_Decompiler.py --mode acs input.o --symbols symbols.json -o output.acs
python ACS_Inspector_Decompiler.py --mode acs input.o --no-infer-names -o output_without_inferred_names.acs
```

Export numeric provenance and Fixed diagnostics:

```bash
python ACS_Inspector_Decompiler.py --mode acs input.o --export-numeric-json Numeric_Provenance.json -o output.acs
python ACS_Inspector_Decompiler.py --mode vars input.o --export-fixed-candidates-json Fixed_Candidates.json -o Variable_Analysis.txt
python ACS_Inspector_Decompiler.py --mode acs input.o --export-fixed-assessment-json Fixed_Assessment.json -o output.acs
```

Export CFG in JSON or DOT format (for DOT, a region name must be specified):

```bash
python ACS_Inspector_Decompiler.py input.o --export-cfg-json CFG.json
python ACS_Inspector_Decompiler.py input.o --export-cfg-dot region.dot --cfg-region "ExampleRegion"
```

Specify a local ACC database or export the current database:

```bash
python ACS_Inspector_Decompiler.py --acc-dir "D:\ACS\ACC" --mode acs input.o -o output.acs
python ACS_Inspector_Decompiler.py --mode accdb -o ACC_Database.txt
python ACS_Inspector_Decompiler.py --export-acc-db ACC_Database.json --mode accdb -o ACC_Database.txt
```

Explicitly specify a library name for an object containing the `ALIB` marker:

```bash
python ACS_Inspector_Decompiler.py --library-name "MyLibrary" --mode acs input.o -o output.acs
```

Display all parameters available in the current version:

```bash
python ACS_Inspector_Decompiler.py --help
```

### CLI Notes

- `--mode cfg` and CFG exports require an input `.o` file.
- `--export-numeric-json`, `--export-fixed-candidates-json`, and `--export-fixed-assessment-json` also require an input `.o` file.
- `--export-cfg-dot` must be used together with `--cfg-region`.
- `--symbols` accepts a JSON object; the JSON root must be an object, not an array or string.
- `--library-name` is an explicit user-provided name. It undergoes strict validation.
- `--acc-dir` selects a local source of ACC definitions for the current run; it does not permit reading the source files of the project itself.

## Exported Results

| File / Mode | Contents |
|---|---|
| `ACS_Decompiled.acs` | Reconstructed ACS source text |
| `P-code.txt` | Object file disassembly |
| `Metadata.txt` | Metadata and diagnostics |
| `Variable_Analysis.txt` | Proposed names, confidence levels, and supporting evidence |
| `Warnings.txt` | Diagnostics and locations requiring manual review |
| `ACC_Database.txt` | Information about the loaded API/special-call database |
| `Numeric_Provenance.json` | Numeric semantic provenance and literal diagnostics |
| `symbols.json` | Exported map of proposed names |
| `CFG.json` / `.dot` | Control-flow graph and merge points |

## Name and Type Recovery

### How to Read Variable Analysis

The report lists variables by scope and shows the proposed name, confidence level, and explanation. The more specific the evidence, the more useful the name. For example, a `GetActorAngle` result may support an angle-related role; using a value in `GetActorProperty` with `APROP_Health` may support a health-related role; passing a value to an API with a known argument type may support the corresponding contract type.

If there is insufficient evidence, a variable may remain `local_N`, `argN`, or receive a neutral name. This is preferable to assigning a convincing-sounding but unsupported name. The report uses the following reference points: high confidence starts at 0.90, medium confidence at 0.75; specific scores should be read together with the explanation of the supporting evidence.

### Numeric Provenance

`Numeric_Provenance.json` links numeric literals to type sources and diagnostics. If an incorrect Fixed conversion is suspected, check:

1. The original P-code and instruction offset;
2. The value provenance and all reaching value paths;
3. API argument/return types;
4. Subsequent arithmetic operations and the consumer of the result;
5. The warning in the ACS output and the corresponding JSON entry.

Do not consider the presence of a Fixed warning as proof that a literal must be Fixed. Similarly, the absence of a warning does not replace semantic verification in critical code.

## Accuracy, Limitations, and Safe Interpretation of Results

- **Names are not original symbols.** In most cases, they are reconstructed semantic roles.
- **Decompilation does not restore lost comments or formatting.** Not all decisions made by the original author can be inferred from bytecode.
- **CFG may be ambiguous.** Some control-flow transitions or regions may require manual review.
- **ACS types cannot always be distinguished unambiguously from `.o` files.** `int`/`bool`, enum, angle, and Fixed may require combined analysis of multiple sources.
- **Fixed candidates are not automatic type assignments.** For disputed constants, use Numeric Provenance and the original P-code.
- **The number's original radix cannot be recovered.** If the compiler retained only the numeric value, the original decimal/hexadecimal notation cannot be determined reliably.
- **The library name may be a placeholder.** The `ALIB` marker does not guarantee that the original `#library` source text is stored in the object file.
- **API profiles must not be mixed.** Use the database for the compiler/engine used to build the object file.
- **GDCC support depends on the completeness and compatibility of the installed GDCC database.** The presence of individual GDCC paths in the code does not mean that every GDCC variant has been fully tested. GDCC format support is experimental.

## Troubleshooting

### An Error Related to `tkinter` Appears on Launch

Install a Python distribution that includes Tkinter. On some Linux distributions, the Tk GUI library is installed separately from the base Python package. Even CLI launches import Tkinter, so the module must be present.

### Some ACC Functions or Constants Are Not Recognized

Check the selected profile and the ACC Database tab. Click "Update libraries from repositories" or provide the correct path using `--acc-dir`. Make sure you are using the database for the required engine version.

### A Q-Zandronum Object Is Analyzed as Standard ACC

Select the Q-Zandronum profile in the GUI and verify that `ACC_Database/Q_Zandr_Database` is installed. Do not copy the standard UZDoom database there as a replacement.

### The `#library` Name Does Not Match the Project

If the name was automatically obtained from the file name, it is a placeholder. Check LOADACS/lump and specify the correct name using the GUI symbol map or `--library-name`.

### A Variable Received `local_N` or a Neutral Name

This means that the available information was insufficient to safely infer a more specific role. Examine all variable usages, its arguments/return values, P-code, and Variable Analysis. Do not add heuristics based solely on the name of a specific project or function: a new rule must be applicable to general ACS patterns.

### A Number Is Unexpectedly Displayed as Fixed

Check Numeric Provenance JSON, the P-code offset, and the value provenance path. Compare them with API contracts and neighboring operations.

## Data Structure Next to the Application

After updating the databases, the following directories may appear next to the main Python file:

```text
ACS_Inspector_Decompiler.py
ACC_Database/
  UZDoom/
  Q_Zandr_Database/
GDCC_Database/
```

The contents of these directories are generated by updating the corresponding repositories and may change independently of the Python script version. It is recommended to keep a backup of the configured database directory before manually replacing files or moving the installation.

---
