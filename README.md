# STS KiCad Part Library

Shared KiCad 10 component library for the Space Team. Its goal is to standardize components across PCB projects, simplify BOM generation and ensure reliable sourcing from Mouser and JLCPCB.

All libraries should follow the [KiCad Library Conventions](https://klc.kicad.org/) where applicable.

## Standard components

The planned standard resistor and capacitor libraries (`standard_resistors.kicad_symdir` and `standard_capacitors.kicad_symdir`) will contain approved components with:

- Standard KiCad symbols and footprints.
- Electrical specifications (value, tolerance, power or voltage rating, etc.).
- Manufacturer, manufacturer part number (MPN), Mouser part number and JLCPCB/LCSC part number.
- Datasheet references.

Component data will be maintained in CSV files and used to generate the symbol libraries. Changes to generated symbols should be made in the CSV files, not in the symbols directly.

Use approved standard components in new designs. Existing designs should be migrated after checking electrical and footprint compatibility.

## Setup

Include this repository as a Git submodule in each PCB project and use relative paths in the KiCad library tables.

### Existing projects

From the repository root, initialize the library after cloning:

```sh
git submodule update --init --recursive
```

### New projects

Create a Git repository and a KiCad project in a subdirectory. Add the library as a submodule from the repository root:

```sh
git submodule add git@github.com:SpaceTeam/STS1_PCB_LIBRARIES.git libs
```

The project structure should look like this:

```text
project/
├── project-kicad/
│   ├── project-kicad.kicad_pro
│   ├── project-kicad.kicad_sch
│   └── project-kicad.kicad_pcb
└── libs/
```

Close KiCad and copy `fp-lib-table` and `sym-lib-table` from `libs/example/` into the KiCad project directory.

Copy the library's `.gitignore` and `.gitattributes` into the project repository root, merging them with existing files if necessary. Configure the Git filter once per computer:

```sh
git config --global filter.kicad_project.clean "sed -E 's/^update=.*$/update=Date/'"
git config --global filter.kicad_project.smudge cat
```

## Notes

- Legacy designs may use the MCP1727 symbol for the MCP1725. Verify pinout, ratings and compatibility against the datasheets before reuse.
