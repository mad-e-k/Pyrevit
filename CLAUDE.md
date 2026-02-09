# CLAUDE.md — AI Assistant Guide for pyRevit

## Project Overview

**pyRevit** is a Rapid Application Development (RAD) environment for **Autodesk Revit**. It enables developers to create automation tools, addons, and scripts that run inside Revit using Python (IronPython/CPython), C#, VB.NET, Ruby, or Dynamo visual programming.

- **Primary language**: Python (~84%), with C# (~15%) for the core runtime
- **License**: GPL-3.0
- **Upstream**: [pyrevitlabs/pyRevit](https://github.com/pyrevitlabs/pyRevit)
- **Docs**: [docs.pyrevitlabs.io](https://docs.pyrevitlabs.io/)

## Repository Structure

```
Pyrevit/
├── pyrevitlib/              # Core Python library modules
│   └── pyrevit/
│       ├── api/             # Revit API wrappers
│       ├── coreutils/       # Utility functions (logging, config, colors, charts)
│       ├── extensions/      # Extension management and parsing
│       ├── forms/           # UI windows and notifications
│       ├── interop/         # External format integration (DXF, IFC, Rhino, Excel, STL)
│       ├── revit/
│       │   ├── db/          # Database operations (create, delete, query, transactions)
│       │   ├── ui/          # User interface components
│       │   ├── geom/        # Geometry operations
│       │   ├── selection/   # Element selection utilities
│       │   └── units/       # Unit conversion
│       ├── runtime/         # Type makers for script formats
│       └── labs/            # .NET interop utilities
├── extensions/              # Built-in pyRevit extensions
├── bin/                     # Binary executables and CLI tools
├── dev/                     # Development resources and scripts
├── docs/                    # Documentation source files
├── release/                 # Release artifacts and installers
├── site-packages/           # Bundled Python dependencies
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── CLAUDE.md                # This file
```

## Extension System Architecture

### Bundle Hierarchy

Extensions map directly to Revit's ribbon UI. The directory structure defines the UI layout:

```
MyExtension.extension/
├── extension.json           # Extension metadata (name, author, deps)
├── startup.py               # Optional: runs once at load time
├── hooks/                   # Optional: Revit event handlers
├── lib/                     # Optional: shared Python/C# libraries
├── bin/                     # Optional: binary files
└── MyTab.tab/
    ├── bundle.yaml          # Tab metadata
    └── MyPanel.panel/
        ├── bundle.yaml      # Panel metadata
        └── MyCommand.pushbutton/
            ├── bundle.yaml  # Button metadata and config
            ├── icon.png     # 32x32 button icon
            └── script.py    # Command implementation
```

### Bundle Types (Folder Suffixes)

| Suffix               | Purpose                                       |
|-----------------------|-----------------------------------------------|
| `.extension`          | Top-level extension container                 |
| `.lib`                | Library extension (no UI, shared code only)   |
| `.tab`                | Ribbon tab                                    |
| `.panel`              | Panel within a tab                            |
| `.pushbutton`         | Standard clickable button (most common)       |
| `.smartbutton`        | Dynamic button with runtime behavior          |
| `.pulldown`           | Dropdown menu container                       |
| `.splitbutton`        | Button with integrated dropdown               |
| `.splitpushbutton`    | Sticky split button                           |
| `.stack`              | Collapsible button group (2-3 buttons)        |
| `.linkbutton`         | External command reference                    |
| `.panelbutton`        | Compact button at panel corner                |
| `.urlbutton`          | Opens a URL                                   |
| `.nobutton`           | Script without UI (accessible via Search)     |
| `.content`            | Loads Revit content (RFA files)               |
| `.invokebutton`       | Invoke button                                 |

### Layout Directives

Inside panel bundles, special folder names control layout:

- `---` (separator): Adds a visual separator between buttons
- `>>>` (slideout): Buttons after this go into a slideout panel

## Script Development

### Supported Languages and File Extensions

| Language    | Extension | Notes                                  |
|-------------|-----------|----------------------------------------|
| Python      | `.py`     | IronPython 2.7 or CPython 3.x         |
| C#          | `.cs`     | Compiled via .NET Framework            |
| VB.NET      | `.vb`     | Visual Basic .NET                      |
| Ruby        | `.rb`     | Ruby scripting                         |
| Dynamo      | `.dyn`    | Visual programming graphs              |

### Script Entry Point Naming

Script files inside a bundle should be named `script.py` (or `script.cs`, etc.). Wildcard naming is also accepted (e.g., `BuildWall_script.py`, `Analyse-script.cs`).

### Built-in Script Context Variables

When a pyRevit script runs, these variables are automatically injected:

```python
__revit__          # Revit Application object (UIApplication)
__commandpath__    # Path to the script's bundle directory
__shiftclick__     # True if Shift was held when clicking the button

# Singletons
HOST_APP           # Revit host information (UIApplication, Document)
EXEC_PARAMS        # Execution metadata and output window reference
```

### Script Output

```python
from pyrevit import script
output = script.get_output()    # Returns output window wrapper
# Supports: markdown, HTML, tables, code blocks, charts, element links
```

### Script Execution Modes

Configured via `bundle.yaml` or `__var__` conventions in Python scripts:

| Mode          | Description                                      |
|---------------|--------------------------------------------------|
| `clean`       | Isolated IronPython engine (no state persistence)|
| `full_frame`  | Output window in full-frame mode                 |
| `persistent`  | Maintain engine state between executions         |
| `context`     | Enable only when conditions met (e.g., `selection`, `zero-doc`) |

## Configuration Files

### `extension.json` (Extension Root)

Defines extension metadata: name, description, author, dependencies, URL, and website.

### `bundle.yaml` (Per Bundle)

Defines per-component metadata:

```yaml
title: My Command Title
tooltip: Description shown on hover
author: Author Name
context:    # When the button is enabled
  - selection
  - active-doc
engine:
  version: 2712    # IronPython engine version
```

## Development Setup (Core C# Development)

### Prerequisites

- **Visual Studio 2022** with .NET desktop development workload
- **Python 3** with **Pipenv** for toolchain scripts
- Git submodules must be initialized

### Build Commands

```bash
# Build in Debug mode
pipenv run pyrevit build products Debug

# Create a development clone
pyrevit clones add dev <path-to-repo>

# Attach clone to a Revit installation for testing
pyrevit attach <clone> <revit-version>
```

### Debugging

Attach Visual Studio debugger to the `revit.exe` process rather than using the IDE's Run button.

## Git Workflow

- Fork the repository and work from the `develop` branch
- Add upstream remote: `git remote add upstream https://github.com/pyrevitlabs/pyRevit.git`
- Initialize submodules after cloning

## Key Development Conventions

### General

- **Bundle naming is critical**: The folder suffix (`.pushbutton`, `.panel`, etc.) determines what UI element is created. Incorrect suffixes will break the extension.
- **One script per bundle**: Each `.pushbutton` (or similar) folder contains exactly one main script file.
- **Icons**: Button icons should be 32x32 PNG files named `icon.png`. Dark theme variants use `icon_dark.png`.
- **Shared code**: Place reusable modules in the extension's `lib/` directory; they become importable by all scripts in that extension.

### Python Scripts

- Use `from pyrevit import revit, DB, UI` for standard Revit API access
- Use `from pyrevit import script` for output, logging, and configuration
- Use `from pyrevit import forms` for UI dialogs and input forms
- Wrap Revit API calls in transactions: `with revit.Transaction("Description"):`
- Use `script.get_logger()` for logging instead of `print` for debug output

### Naming

- Extension folders: `PascalCase` or descriptive names followed by `.extension`
- Tab/Panel/Button folders: Descriptive names matching the UI label, followed by the bundle suffix
- Script files: `script.py` (preferred) or `{name}_script.py`
- Library modules: Standard Python naming (`snake_case.py`)

## Common pyRevit API Patterns

```python
# Standard imports
from pyrevit import revit, DB, UI, script, forms

# Get current document
doc = revit.doc

# Transaction wrapper
with revit.Transaction("My Operation"):
    # Revit API calls here
    wall = DB.Wall.Create(doc, line, level_id, False)

# User input
selected = forms.select_views(title="Select Views")

# Output
output = script.get_output()
output.print_md("## Results")
output.print_table(data, columns=["Name", "Value"])
```

## Hook System

Extensions can respond to Revit events via hook scripts in `hooks/`:

```
hooks/
├── doc-opened.py           # Runs when a document is opened
├── doc-closing.py          # Runs when a document is closing
├── app-init.py             # Runs at application startup
└── command-before-exec[ID].py  # Runs before a specific command
```

## Testing

- No automated test framework is built into pyRevit; testing is done manually within Revit
- Create a development clone, attach it to Revit, and test scripts interactively
- Debug by attaching Visual Studio to the running Revit process
- Use `script.get_logger()` with appropriate log levels for troubleshooting

## Tips for AI Assistants

1. **Always respect the bundle folder naming convention** — incorrect suffixes break the entire extension
2. **Revit API requires transactions** for any model modification — never forget `revit.Transaction()`
3. **IronPython 2.7 limitations apply** unless CPython engine is explicitly configured — no f-strings, no `async/await`, limited stdlib
4. **Scripts run inside Revit's process** — long-running operations freeze the UI; use background workers for heavy computation
5. **The `DB` namespace is `Autodesk.Revit.DB`** and `UI` is `Autodesk.Revit.UI` — these are .NET assemblies accessed via IronPython's CLR integration
6. **`bundle.yaml` context rules** control when buttons are enabled — understand `selection`, `active-doc`, `zero-doc`, and version-specific contexts
7. **File paths in Revit scripts** should use raw strings or `os.path` — backslashes in Windows paths cause issues otherwise
8. **Element IDs are integers** in the Revit API — use `DB.ElementId(int_value)` to create them
9. **When creating new commands**, start with a `.pushbutton` bundle containing `script.py`, `icon.png`, and optionally `bundle.yaml`
10. **Shared libraries** go in the extension's `lib/` folder, not in individual button bundles
