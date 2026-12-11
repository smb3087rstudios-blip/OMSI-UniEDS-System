# UniEDS — Universal Electronic Destination System

**A modular and configurable electronic destination display system for OMSI 2.**

UniEDS is an extensively modified and refactored destination display system based on the original matrix script by Marcel Kuhnt.

The project aims to provide a universal rendering system capable of simulating destination displays from multiple manufacturers, across different resolutions and display technologies, without requiring a separate rendering script for each configuration.

## Features

- Configurable display dimensions.
- Automatic font selection based on available display space.
- Single-line and double-line destination layouts.
- Independent front, side and rear display rendering.
- Configurable route number formatting.
- Multipage destination support.
- HOF-based formatting commands.
- UniEDS-specific destination overrides with automatic fallback.
- Custom bitmap loading.
- Manufacturer-specific font architecture.
- Simulated flip-dot refresh animation and defective pixels.
- Dedicated `UniEDS_` variable namespace.
- Separation between controller inputs and display rendering.

## Display configurations

| Resolution | Intended display type |
|---|---|
| 115×16 | Mobitec |
| 126×16 | LAWO / Mobitec |
| 140×16 | Mobitec |
| 144×19 | Hanover |

Custom resolutions can be configured by modifying the appropriate constfile and model configuration.

### Standard texture dimensions

UniEDS uses the following recommended universal texture configuration:

| Texture | Dimensions |
|---|---|
| Source (Speicher) | 256×64 |
| Output | 2048×512 |
| Pixel scaling factor | 8 |

The active display regions are determined by the configured display dimensions rather than the allocated texture size.

## HOF formatting commands

Formatting commands are appended to destination strings.

| Command | Description |
|---|---|
| `*B` | Bold font preference |
| `*T` | Tall font preference |
| `*S` | Short font preference |
| `*N` | Narrow font preference |
| `*W` | Wide font preference |
| `*NN` | Hide route number |
| `*NB` | Bold route number |
| `*L[text]` | Override the displayed route number |
| `*<` | Left alignment |
| `*>` | Right alignment |
| `*C` | Centre alignment |

Example:

```
JUMBO GARDEN*T*W
via MILL COURT*S*N
```

This displays the upper line using a tall, wide font preference and the lower line using a short, narrow font preference.

## HOF destination overrides

UniEDS supports its own destination entries independently of conventional destination display systems.

| Destination code range | Purpose |
|---|---|
| 00000–00999 | Conventional destinations |
| 01000–09999 | Conventional additional pages |
| 34990 | UniEDS configuration |
| 40000–40999 | UniEDS destination overrides |
| 41000–49999 | Additional UniEDS pages |

For example, destination `00071` can be overridden using `40071`, with additional pages at `41071`, `42071` and so on.

If a UniEDS override is unavailable, the system falls back to the conventional destination entry.

This allows UniEDS, Krüger++, ANNAX and conventional destination systems to coexist within the same HOF file.

## Custom bitmap support

Custom destination bitmaps are stored according to the display manufacturer and front display resolution.

```
Vehicles/
└── Anzeigen/
    └── UniEDS/
        ├── Mobitec/
        │   ├── 115x16/
        │   ├── 126x16/
        │   └── 140x16/
        └── Hanover/
            └── 144x19/
```

Bitmaps should follow the configured source texture layout. The recommended universal bitmap canvas is 256×64 pixels.

The bitmap filename is specified in the corresponding HOF bitmap field.

## Repository contents

| File | Purpose |
|---|---|
| `UniEDS.osc` | Main rendering script |
| `UniEDS_varlist.txt` | Numeric variable declarations |
| `UniEDS_stringvarlist.txt` | String variable declarations |
| `UniEDS_constfile_126x16.txt` | 126×16 configuration |
| `UniEDS_constfile_140x16.txt` | 140×16 configuration |
| `UniEDS_constfile_144x19.txt` | 144×19 configuration |

## Installation

UniEDS is intended primarily for bus developers and experienced OMSI modders.

It is not a drag-and-drop replacement for every existing destination display system.

Integration requires:

1. Registering the script and variable lists in the vehicle configuration.
2. Selecting or creating a suitable constfile.
3. Configuring the required script textures.
4. Adjusting the display meshes and UV mapping.
5. Integrating the destination controller.
6. Installing the required font assets.
7. Configuring the HOF file where necessary.

Detailed integration documentation will be made available as development progresses.

## Development roadmap

- [x] v0.1 — Initial Mobitec display implementation
- [x] v0.2 — Renderer refactoring and resolution independence
- [ ] v0.3 — Multiple font sets and LED display support
- [x] v0.4 — UniEDS-specific HOF destination overrides
- [ ] v0.5 — Expanded formatting commands
- [x] v0.6 — Custom bitmap loading
- [ ] v1.0 — Stable public release and documentation
- [ ] Future — Additional manufacturers and display configurations

Development milestones may be implemented out of numerical order.

## Project status

UniEDS is currently under active development. Features, configuration formats and internal implementation details may change before the first stable public release.

Bug reports and feature suggestions are welcome through GitHub Issues.

## Credits

- **Marcel Kuhnt** — Original OMSI matrix display script.
- **SMB3087R** — UniEDS development, refactoring and additional functionality.

This project is an unofficial modification for OMSI 2 and is not affiliated with the manufacturers of the destination display systems simulated.

Third-party fonts and assets remain the property of their respective owners.
