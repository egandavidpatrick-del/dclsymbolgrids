
![GitHub Stars](https://img.shields.io/github/stars/egandavidpatrick-del/saubon-synogen?style=social)
![GitHub Issues](https://img.shields.io/github/issues/egandavidpatrick-del/saubon-synogen)
![License](https://img.shields.io/github/license/egandavidpatrick-del/saubon-synogen)
![Last Commit](https://img.shields.io/github/last-commit/egandavidpatrick-del/saubon-synogen)


#  Custom DCL (Dialog Control Language) Symbol Grids Powered by AutoLISP

## Scroll down to the table of contents and select the Live Demo link to view demo video.

A bespoke AutoLISP and DCL CAD utility developed as an enterprise standards framework to showcase how large-scale symbol libraries can be searched, governed, and inserted rapidly within the AEC (Architecture, Engineering & Construction) industry.

Standard CAD Tool Palettes quickly become unwieldy as discipline libraries grow, forcing engineers into intensive manual scrolling while leaving block scaling, layer assignment, and file paths vulnerable to local user overrides. Across multi-office engineering organisations, maintaining consistent palette configurations and network paths is notoriously brittle.

The DCL Symbols Grid solves this by combining dynamic profile-variable path resolution, real-time plain-English keyword search, discipline category filtering, on-demand layer generation, 1:1 scale enforcement, and conditional attribute prompting into a single, zero-clutter modal CAD workflow.

### Repository Scope

> Built as a bespoke production tool, the underlying source code is proprietary and remains private. This repository serves as a visual case study, featuring interface screenshots and demonstration videos of the live workflow.


# The problem

Instead of forcing engineers to scroll endlessly through crowded Tool Palettes, this custom DCL Symbols Grid lets you filter by discipline or search in plain English to find and place any symbol in seconds.

# 🧭  DCL (Dialog Control Language) Symbol Grids

<i>Preloaded with 100 sample symbols, DCL Symbols Grid provides a fast, intuitive way to locate and insert standardised CAD blocks in just a few clicks. Filtering and rendering across large symbol libraries executes almost instantaneously</i>
<p align="left">
<img src="/images/image1.png" width="75%" alt="Auto Document Issue Updater Main User Interface">
</p>
💡 **Tip:** Click the hero image to view the full-size version.

---
<a id="enterprise-project"></a>

## 📑 Table of Contents

| 📖 Overview | 🛠️ Technical | 📚 Resources | 📈 About |
|:-----------:|:------------:|:------------:|:----------:|
| 🌐 [Platform Overview](#platform-overview) | ✨ [Key Features](#key-features) | 📦 [Contents](#repository-contents) | 📊 [Results](#results) |
| 💡 [Solution](#solution) | 🛠️ [Tech Stack](#tech-stack) | 📚 [Documentation](#documentation) | 🚦 [Project Status](#project-status) |
| 👥 [Who Is It For](#who-is-it-for) |🏗️ [Architecture](#enola-architecture) | 🖼️ [Screenshots](#screenshots-project-navigator--enola) | 👤 [Author](#author) |
| 🚀 [Why It's Better](#why-is-it-better-than-traditional-workflows)  | ⚙️ [Infrastructure](#operational-infrastructure) | 🔴 [Live Demo](#live-demo) | |

 | | |

---
## 🏗 Software Design Philosophy

> **No AI. No ML No fluff. Just engineering.**

DCL (Dialog Control Language) Symbol Grids is built like the structures I trust — with reinforced concrete and steel. What that means for your company's workflow:

* **Predictable:** It does exactly what you expect, every single time you run it.
* **Dependable:** Zero "calls home." No hidden telemetry, no internet required, and no random updates breaking your pipeline.
* **Built to Last:** Engineered for real CAD production environments, not flash demos or software trends.

I build software the way it was 20 years ago: solve the actual problem, then get out of your way. Like a good bridge, it should work flawlessly on day 1 and day 1,001. Same result. No surprises. That’s the standard I hold myself to. That’s DCL (Dialog Control Language) Symbol Grids.

---

[Back to top](#enterprise-project)
<a id="platform-overview"></a>
## 🌐 Platform Overview
The DCL (Dialog Control Language) Symbol Grids was originally developed for the AEC (Architecture, Engineering & Construction) industry, where organisations commonly insert symbols into their drawings.

[Back to top](#enterprise-project)
<a id="repository-contents"></a>
## 📦 Repository Contents

```text

/images/
  DCL (Dialog Control Language) Symbol Grids User Interface

```

---
[Back to top](#enterprise-project)
<a id="documentation"></a>
## 📚 Documentation

This repository includes:

* Application Screenshots
---
[Back to top](#enterprise-project)
<a id="key-features"></a>
## ✨Key Features

- **Instant Plain-English Search & Category Filtering:** Filter across large symbol libraries in real time by discipline category (All Categories, HV, LV, Switchgear) or partial plain-English keywords—eliminating the intensive scrolling of standard CAD Tool Palettes.
- **High-Density 48-Tile Visual Grid (6 × 8):** Displays 48 vector slide previews per page from a self-contained .slb slide library with single-click selection highlighting and double-click placement.
  
- **Zero-Clutter Modal Interface:** Closes automatically the moment a symbol is selected for placement, returning 100% of the drawing canvas without docking palettes or permanent screen bloat.
  
- **On-Demand Discipline Layer Enforcement:** Automatically creates the required standardised layer (E-HV, E-LV, E-SWG) with predefined CAD color properties only when a symbol is placed—keeping drawings clean and free of unused layers.
  
- **Verified 1:1 Scale & Conditional Attribute Prompting:** Inserts master .dwg blocks at an explicit scale factor with silent background execution, launching DDATTE automatically only when an attributed block is placed.
  
- **Profile-Variable Driven Architecture:** Resolves all .dcl, .slb, and .dwg library paths dynamically via AutoCAD registry profile variables (GH_ELEC_617), enabling zero-touch server, drive, or cloud migration without modifying AutoLISP code.
  
- **Cross-Platform Classic AutoLISP Engine:** Written in 100% pure classic AutoLISP and DCL with zero external .NET, ARX, or vl-* dependencies—running natively across AutoCAD, BricsCAD, progeCAD, and IntelliCAD environments.
---

[Back to top](#enterprise-project)
<a id="tech-stack"></a>
## 🛠 Tech Stack

| Component                           | Technology                                                                | Responsibility                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| GH_ELEC_617.dcl                     | DCL (Dialog Control Language)                                             | Defines the modal 6×8 visual grid layout, search/category controls, and scale inputs                                            |
| GH_ELEC_617.slb                     | Compiled CAD Vector Slide Archive                                         | Stores pre-rendered vector previews for instant zero-lag tile rendering                                                         |
| Symbols.lsp                         | Classic AutoLISP                                                          | Controls DCL event handling, search filtering, environment-variable path resolution, layer generation, and block insertion      |
| ghsymbols.lsp                       | Classic AutoLISP                                                          | Scans configured `GH_*` environment variables, presents a command-line selector when multiple disciplines exist, and delegates execution     |
--- 

[Back to top](#enterprise-project)
<a id="enola-architecture"></a>
## 🏗️  DCL (Dialog Control Language) Symbol Grids Architecture 

DCL Symbols Grid follows a decoupled, three-tier enterprise CAD architecture that separates OS-level environment routing, modal UI presentation, and automated drawing insertion—allowing IT administrators to relocate symbol libraries without modifying a single line of AutoLISP or DCL code.

<img src="/images/image2.jpg" width="50%" alt="DCL (Dialog Control Language) Symbol Grids Architecture">

### Component Breakdown

| Component | Technology | Responsibility |
| :--- | :--- | :--- |
| **OS Environment Variables** | Windows System / User Env (`GH_*`) | Decouples physical network, local, or cloud paths from application code for zero-touch IT relocation |
| **Governance Router (`ghsymbols.lsp`)** | Classic AutoLISP | Scans configured `GH_*` environment variables, presents a command-line selector when multiple disciplines exist, and delegates execution |
| **Core Driver (`Symbols.lsp`)** | Classic AutoLISP (`vl-*` free) | Manages DCL dialog lifecycle, real-time substring search, pagination, on-demand layer creation (`entmake`), 1:1 block insertion, and conditional `DDATTE` attribute editing |
| **Dialog UI (`GH_ELEC_617.dcl`)** | DCL (Dialog Control Language) | Renders the modal 48-tile (`6 × 8`) visual grid, category dropdown, keyword search bar, and insertion scale input |
| **Slide Library (`GH_ELEC_617.slb`)** | Binary CAD Vector Slide Archive | Packages pre-rendered `.sld` vector slides into a single binary file for instantaneous preview rendering inside DCL `image_button` tiles |
| **Master Symbol Blocks (`*.dwg`)** | Standardised 1:1 CAD Drawings | Plain-English named block definitions drawn on Layer `0` (`ByLayer`), organised into discipline subfolders (`HV`, `LV`, `Switchgear`) |

### End-to-End Execution Workflow

 1. **Dynamic Discovery:** The user invokes GHSYMBOLS (or SYMBOLS), and the router reads AutoCAD registry profile variables (getenv) to locate the active discipline directory without hardcoded drive letters.
 
 2. **Instant Preview & Filtering:** Symbols.lsp loads GH_ELEC_617.dcl and streams vector previews directly from GH_ELEC_617.slb into the 48-tile grid, filtering in real time as the user selects a category or types a plain-English search term.

 3. **Zero-Clutter Handoff:** Double-clicking a tile (or clicking Insert) captures the chosen symbol and scale factor, immediately unloads the DCL dialog to restore 100% of the viewport, and prompts for an insertion point.

 4. **Standards-Compliant Placement:** If the user picks a point (cancelling with Esc leaves the drawing untouched), gh-insert-symbol verifies the .dwg file, creates the target discipline layer on demand (E-HV, E-LV, or E-SWG), inserts the block at the specified scale with command echoing suppressed, and automatically opens DDATTE only if the block contains attributes.

---

[Back to top](#enterprise-project)
<a id="screenshots-project-navigator--enola"></a>
## 🖼️ Screenshots DCL (Dialog Control Language) Symbol Grids

<h3>DCL (Dialog Control Language) Symbol Grids</h3>

<p align="left">
  <img src="./images/image1.png" width="49%" alt="alt="Auto Document Issue Register  - File Menu Options"
</p>

💡 **Tip:** Click the image for the full-size version.

---

<a id="solution"></a>
[Back to top](#enterprise-project)
## 💡 Solution

**DCL Symbols Grid** replaces cumbersome, path-brittle CAD Tool Palettes with a lightweight, modal visual browser built entirely in classic AutoLISP and DCL—allowing engineers to search, preview, and place standardised CAD blocks in seconds.

* **Eliminates Palette Scrolling:** Combines a real-time plain-English keyword search and discipline category filter (`All Categories`, `HV`, `LV`, `Switchgear`) across a high-density 48-tile (`6 × 8`) slide grid so any symbol can be located in seconds.
* **Reclaims Full Screen Space:** Runs as a transient modal dialog that closes immediately upon symbol selection, returning 100% of the drawing viewport without permanent docking palettes.
* **Enforces Drawing Standards Automatically:** Generates the required discipline layer (`E-HV`, `E-LV`, `E-SWG`) on demand only when a block is placed, inserts master `.dwg` blocks at a verified 1:1 scale factor, and launches `DDATTE` attribute editing exclusively when attributed blocks are inserted.
* **Zero-Touch Enterprise Deployment:** Resolves all `.dcl`, `.slb`, and `.dwg` paths dynamically through AutoCAD registry profile variables (`GH_*`) with zero external `.NET`, ARX, or `vl-*` dependencies—enabling seamless IT relocation across servers or cloud drives and native compatibility across AutoCAD, BricsCAD, progeCAD, and IntelliCAD.

---
[Back to top](#enterprise-project)
<a id="who-is-it-for"></a>
## 👥 Who Is It For?

**DCL Symbols Grid** is designed for engineering consultancies, design teams, and CAD governance leaders operating across the **AEC (Architecture, Engineering & Construction)** sector:

* **CAD & BIM Managers:** Seeking a centrally governed, low-maintenance alternative to bloated `.xtp` Tool Palettes that enforces layer standards, 1:1 block scaling, and consistent symbol libraries across multi-office teams.
* **Electrical, Instrumentation & Mechanical Design Engineers:** Working daily in schematic, P&ID, or layout drawings who need to find and place standard symbols in seconds without endless palette scrolling or cluttered viewports.
* **IT Infrastructure & Enterprise Deployment Teams:** Requiring zero-touch deployment across Windows workstations—where library paths can be redirected across network shares, DFS caches, or cloud drives via AutoCAD registry profile variables (`GH_*`) without touching application code.
* **Multi-CAD Environments:** Organisations running mixed fleets of **AutoCAD**, **BricsCAD**, **progeCAD**, or **IntelliCAD** that need a 100% pure classic AutoLISP and DCL solution with zero `.NET` or proprietary API dependencies.


---
[Back to top](#enterprise-project)
<a id="why-is-it-better-than-traditional-workflows"></a>
## 🚀 Why Is It Better Than Traditional Workflows?

Traditional CAD symbol workflows rely on **Tool Palettes (`.xtp`)**, **DesignCenter**, or manual **`INSERT` browsing**—all of which degrade rapidly as discipline libraries scale into hundreds of components across multi-office engineering teams.

| Workflow Dimension | Traditional Tool Palettes / Manual Insert | DCL Symbols Grid |
| :--- | :--- | :--- |
| **Symbol Discovery** | Intensive manual scrolling through long vertical tabs or nested folder trees | **Instant plain-English keyword search** paired with discipline category filtering |
| **Screen Real Estate** | Docked palettes permanently consume 15%–25% of the drawing viewport | **Transient modal grid** closes upon selection, returning **100% of the canvas** |
| **Path & Server Migration** | Hardcoded XML paths break whenever drives move (`C:\` → `X:\` or cloud shares), causing missing-icon errors | **OS environment-variable routing (`GH_*`)** redirects entire libraries with zero code or profile edits |
| **Layer & Scale Governance** | Relies on user discipline or pre-bloated template layers; blocks often land on the wrong layer or scale | **On-demand discipline layer creation (`E-HV`, `E-LV`, `E-SWG`)** and verified 1:1 scale enforcement |
| **Attribute Handling** | Either interrupts every placement with attribute prompts or leaves tags unedited | **Silent background placement** that launches `DDATTE` *only* when an attributed block is inserted |
| **Deployment & Portability** | Heavy `.xtp` XML caches and `.NET`/ARX add-ins prone to profile corruption across CAD versions | **100% pure classic AutoLISP & DCL** (`vl-*` free) running natively across AutoCAD, BricsCAD, progeCAD, and IntelliCAD |

---
[Back to top](#enterprise-project)
<a id="operational-infrastructure"></a>
## ⚙️ Operational Infrastructure

**DCL Symbols Grid** is engineered for zero-touch enterprise rollout, relying strictly on native Windows OS environment variables and a locked-down, read-only directory structure rather than local registry hacks, hardcoded drive letters, or user-editable profile paths.

#### 1. OS Environment-Variable Resolution (`GH_*`)
Physical storage locations are decoupled from application logic via Windows System or User environment variables pushed through **Group Policy (GPO)** or **Microsoft Intune**:

#### Global Deployment Strategy

To eliminate latency across international offices, global deployment relies on Differential File Synchronisation (local caching and SSD mirroring). This approach ensures that the central master file—along with any real-time updates—is pushed instantly to every workstation worldwide. By running locally rather than over a network, users experience near-instantaneous speeds when navigating the DCL Symbol Grids. The AutoCAD registry profile variables would typically point to the directories as defined below on each workstation as shown in the example enterprise path column below:

The following directory has to be included in the AutoCAD search path for each workstation:

C:\ProgramData\PM_CAD_Standards\Startup_LISP

Every AutoCAD workstation globally will have a custom ribbon with a symbols launch button to initialise the DCL Symbol Grids. The initialiser is as follows:

<i>^C^C(if (not c:pmsymbols)(load "ghsymbols.lsp"))(ghsymbols)</i>

The command above fires the ghsymbols governance router lisp delegator. 


| Environment Variable | Target Discipline Library | Example Enterprise Path |
| :--- | :--- | :--- |
| **`GH_ELEC_617`** | IEC 60617 Electrical Symbols | `C:\ProgramData\GH_CAD_STANDARDS\Symbols\GH_ELEC_617` |
| **`GH_ELEC_IEEE`** | IEEE / ANSI Electrical Symbols | `C:\ProgramData\GH_CAD_STANDARDS\Symbols\GH_ELEC_IEEE` |
| **`GH_PID_ISA`** | ISA S5.1 Process & Instrumentation | `C:\ProgramData\GH_CAD_STANDARDS\Symbols\GH_PID_ISA` |
| **`GH_MECH_ISO`** | ISO Mechanical & Piping Symbols | `C:\ProgramData\GH_CAD_STANDARDS\Symbols\GH_MECH_ISO` |

* **Independent Relocation:** IT administrators can migrate the entire `Symbols` tree—or offload a single discipline library to a regional DFS share or cloud cache—simply by updating its environment variable, with zero changes required in `ghsymbols.lsp` or `Symbols.lsp`.
* **Graceful Offline Fallback:** If an environment variable is unset during local workstation testing, the driver automatically falls back to a standard local path without throwing runtime errors.

#### 2. Standardised Repository Topology
Each discipline package follows an identical, predictable folder layout so the governance router (`ghsymbols.lsp`) and UI driver (`Symbols.lsp`) operate identically across every engineering department:

```text
GH_CAD_STANDARDS/
└── Symbols/
    └── GH_ELEC_617/                  <-- Resolved via GH_ELEC_617 env var
        ├── Symbols/                  <-- Runtime UI & compiled slide assets
        │   ├── GH_ELEC_617.dcl       <-- Modal 6x8 DCL dialog definition
        │   ├── GH_ELEC_617.slb       <-- Self-contained binary vector slide archive
        │   └── Symbols.lsp           <-- Classic AutoLISP driver & insertion engine
        ├── HV/                       <-- Standardized 1:1 High-Voltage .dwg blocks
        ├── LV/                       <-- Standardized 1:1 Low-Voltage .dwg blocks
        └── Switchgear/               <-- Standardized 1:1 Switchgear .dwg blocks
```

#### 3. Runtime & Compatibility Footprint
* **Zero External Dependencies:** Built in 100% pure classic AutoLISP and DCL (`vl-*` free), eliminating `.NET` runtime version conflicts, ARX recompilation across CAD releases, and third-party DLL security whitelisting.
* **Multi-CAD Engine Support:** Runs natively on **AutoCAD**, **BricsCAD**, **progeCAD**, and **IntelliCAD** using standard built-in DCL and slide-library (`slide_image`) rendering engines.
* **Non-Destructive Drawing Execution:** Verifies target `.dwg` block availability *before* modifying active layers or system variables, and wraps execution in local `*error*` handlers so `Esc` cancellations leave the drawing environment completely untouched.

---
[Back to top](#enterprise-project)
<a id="live-demo"></a>
## 🔴 Live Demo

[Locate and insert symbols from large symbol sets into your drawing the quick and easy way Demo video](https://youtu.be/KnZGSfpcWVQ)

---
[Back to top](#enterprise-project)
<a id="results"></a>
## 📊 Results

In production case-study benchmarking across a **100-symbol IEEE electrical library**, **DCL Symbols Grid** delivered measurable improvements in symbol lookup speed, drawing hygiene, and IT maintainability compared to traditional CAD Tool Palettes:

* **3-Click Symbol Placement:** Engineers locate, preview, and place any standardised block into a drawing in **3 clicks**—eliminating the multi-second vertical scrolling and tab hunting required in crowded Tool Palettes.
  
* **Sub-Second Search & Grid Rendering:** Real-time plain-English keyword filtering and category switching across all **100 symbols** execute instantaneously, rendering **48 vector previews per page** directly from the compiled `.slb` archive with zero UI lag.
  
* **100% Viewport Recovery:** Unlike docked palettes that permanently occupy 15%–25% of screen space, the transient DCL dialog unloads immediately upon symbol selection, returning **100% of the active drawing canvas**.
  
* **Zero Layer Bloat & 100% Standards Compliance:** Every placed symbol lands automatically on its designated discipline layer (`E-HV`, `E-LV`, `E-SWG`) at a verified **1:1 scale**, while unused discipline layers are never created in the drawing database—and pressing `Esc` mid-command leaves the drawing completely untouched.
  
* **Zero-Touch Library Relocation:** Migrating the entire symbol repository across local drives, network shares, or cloud directories requires updating a single OS environment variable (`GH_*`), resulting in **zero broken icon paths** and **zero AutoLISP code edits**.

[Back to top](#enterprise-project)
<a id="project-status"></a>
## 🚦 Project Status

✅ Completed Project  

---
[Back to top](#enterprise-project)
<a id="author"></a>
## 👤 Author

David Egan

Sole Software Developer, Systems Designer, and Solutions Architect for the DCL (Dialog Control Language) Symbol Grids

<a href="https://www.linkedin.com/in/davidpatrickegan">LinkedIn</a> 
