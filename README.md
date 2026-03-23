# Virtuoso Skills

A collection of Claude Code skills for working with Cadence Virtuoso using the [skillbridge](https://github.com/unihd-cag/skillbridge) Python bridge.

## Overview

These skills enable Claude Code to interact with Cadence Virtuoso IC design tools through Python, automating tasks like:

- Connecting to Virtuoso workspaces
- Searching and exploring Skill functions
- Generating Python automation scripts
- Editing schematics
- Exporting design data

## Skills

### 1. workspace-connector
Connect to Cadence Virtuoso and manage workspace sessions.

**Triggers:** Virtuoso, Cadence, skillbridge, IC design, connecting to Virtuoso, workspace setup

### 2. skill-function-lookup
Search and explore Virtuoso Skill functions.

**Triggers:** Search Skill functions, find Virtuoso functions, look up Cadence commands, function prefixes

### 3. py-generator
Generate Python automation scripts for Virtuoso.

**Triggers:** Automate Virtuoso, create Python scripts, batch operations, automation code

### 4. schematic-design
Work with Virtuoso schematics.

**Triggers:** Schematics, circuit diagrams, instances, nets, pins, schematic editing

### 5. data-export
Export Virtuoso data to various formats.

**Triggers:** Export data, CSV, Excel, analysis, reporting, data extraction

## Prerequisites

- Cadence Virtuoso IC 6.1.7 or higher
- Python 3.8+
- skillbridge installed: `pip install skillbridge`

## Quick Start

1. **Install skillbridge:**
   ```bash
   pip install skillbridge
   ```

2. **Start the Virtuoso Skill server:**
   ```
   load("<path-to-skillbridge>/skillbridge/server/python_server.il")
   ```

3. **Connect from Python:**
   ```python
   from skillbridge import Workspace
   ws = Workspace.open()
   ```

## Installation

Copy each skill folder to your Claude Code skills directory:

```bash
cp -r workspace-connector ~/.claude/skills/
cp -r skill-function-lookup ~/.claude/skills/
cp -r py-generator ~/.claude/skills/
cp -r schematic-design ~/.claude/skills/
cp -r data-export ~/.claude/skills/
```

## Skillbridge Submodule

This repository includes skillbridge as a submodule:

```bash
git submodule add https://github.com/unihd-cag/skillbridge.git skillbridge
```

## Example Workflow

```python
# Connect to Virtuoso
from skillbridge import Workspace
ws = Workspace.open()

# Get current schematic
sch = ws.sch
ge = ws.ge
cv = ge.get_edit_cell_view()

# Get all instances
instances = sch.get_instances(cv)
print(f"Found {len(instances)} instances")

# Export to CSV
import csv
with open('instances.csv', 'w') as f:
    writer = csv.writer(f)
    writer.writerow(['Instance', 'Cell', 'Value'])
    for inst in instances:
        writer.writerow([inst.inst_name, inst.master_cell, getattr(inst, 'value', '')])
```

## License

MIT License - see LICENSE.txt in each skill folder.

## Related Resources

- [skillbridge Documentation](https://unihd-cag.github.io/skillbridge/)
- [skillbridge GitHub](https://github.com/unihd-cag/skillbridge)
- [Cadence Virtuoso Documentation](https://support.cadence.com/)