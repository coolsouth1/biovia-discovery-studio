<h1 align="center">Biovia Discovery Studio - Molecular Modeling Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Biovia Discovery Studio - protein structure analysis, molecular dynamics, docking simulation, homology modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Biovia Discovery Studio on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Install in One Click</h2>

<p align="center">
  <a href="https://coolsouth1.github.io/biovia-discovery-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Biovia Discovery Studio

Biovia Discovery Studio is a life science modeling and simulation environment from Dassault Systemes. It covers protein structure analysis, molecular dynamics, docking, and homology modeling for researchers working with biomolecular data on Windows workstations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (1909 or later) | Windows 11 64-bit (22H2 or later) |
| CPU | Quad-core 2.5 GHz | 8-core 3.0 GHz or higher |
| RAM | 8 GB | 32 GB |
| GPU | DirectX 11 integrated graphics | Dedicated GPU with 4 GB VRAM for MD visualization |
| Storage | 20 GB free | 100 GB SSD |
| Display | 1366x768 | 1920x1080 or higher |

## Recipes

### Recipe 1: Load and inspect a PDB structure

Read a protein structure from the Protein Data Bank and check its chains and ligands.

1. Open File > Open, switch the file filter to PDB and select your `.pdb` file.
2. In the Structure window, right-click a chain in the hierarchy tree and choose Select Chain.
3. Open the Sequence view to confirm residue numbering and missing loops.
4. Use Analyze > Ramachandran Plot to check backbone geometry.

**Gotcha:** PDB files often carry alternate location (altloc) atoms; pick a primary altloc in the Open dialog or duplicate atoms will confuse selection.

### Recipe 2: Prepare a protein for docking

Clean a receptor structure and assign protonation states before docking.

1. Open Tools > Prepare Proteins > Prepare Protein and select your loaded structure.
2. Set the pH for protonation assignment and allow the wizard to remove waters and heteroatoms.
3. Review flagged residues in the log pane and fix missing atoms with the provided loop and side-chain repair.
4. Save the prepared receptor as a `.dsv` project file.

**Gotcha:** Metallic ions coordinated to the active site are removed by default; re-add them manually if they are part of the binding mechanism.

### Recipe 3: Run a molecular dynamics equilibration

Bring a solvated system to target temperature and pressure before production MD.

1. Open Protocols > Simulation > Standard Dynamics Cascade and load your prepared system.
2. Set the equilibration stage to NVT for 100 ps at 300 K with the CHARMm force field.
3. Schedule the NPT stage at 1 bar and enable SHAKE constraints on hydrogen bonds.
4. Launch the job and monitor energy and temperature in the job status window.

**Gotcha:** Topology mismatches after adding solvent produce an immediate input error; rerun system preparation with the same force field as the MD stage.

### Recipe 4: Dock a ligand into a defined binding site

Place a small molecule into a receptor pocket and score the poses.

1. Open Protocols > Receptor-Ligand Interactions > Dock Ligands (CDOCKER) from the protocol browser.
2. Define the binding site by selecting a bound co-crystal ligand or picking pocket residues.
3. Load the ligand from a `.mol2` or SDF file, generate conformers, and set the number of top poses.
4. Run the job and inspect the score table plus 3D interaction map of the top pose.

**Gotcha:** Ligand files without explicit hydrogens cause conformer generation to fail silently; protonate and re-save the ligand first.

### Recipe 5: Build a homology model from a template

Generate a 3D model for a sequence that shares identity with a known structure.

1. Open Protocols > Homology Modeling > Build Homology Models and paste your target sequence.
2. Search the PDB for templates, select one, and align the target to the template.
3. Choose a loop modeling method and run the model generation.
4. Validate the output with the PDF report and Ramachandran statistics.

**Gotcha:** Templates below 30 percent identity usually need manual alignment editing before model building, or the core will be misaligned.

### Recipe 6: Export a publication-quality figure

Capture a labeled structure rendering for a paper or report.
​
1. Open View > Display Style and switch to a stick or cartoon representation.
2. Use the color-by menu to color by chain or secondary structure.
3. Add labels to key residues with the Label tool in the Graphics toolbar.
4. Choose File > Save As and export as PNG or TIFF at 300 dpi.

**Gotcha:** The on-screen renderer is not the export renderer; turn on high-quality rendering before export or bonds will look jagged.

## FAQ

### Can I open and edit files created in older Discovery Studio versions?

Yes, the current release reads legacy `.dsv` and `.sd` project files, though some deprecated protocol nodes are replaced by their current equivalents and require reconfiguration.

### Does the software support GPU acceleration for molecular dynamics?

GPU acceleration is available for supported CHARMm MD configurations through the job scheduler settings, but it requires a compatible CUDA driver and a GPU that passes the built-in hardware check.

### How do I run jobs on a remote Linux cluster from the Windows client?

Configure the remote host in Tools > Server Profiles, then submit protocols through the job control panel, which sends inputs over SSH and retrieves results automatically.

### Can I script repeated modeling tasks in Python?

Yes, the Python scripting interface exposes the protocol API, so batch docking or MD prep workflows can be driven from a `.py` script inside the Pipeline Pilot style interface.

## Notes
​
Biovia and Discovery Studio are trademarks of Dassault Systemes or its subsidiaries. Windows is a trademark of Microsoft Corporation. This page is an independent reference and is not affiliated with or endorsed by Dassault Systemes.

<!-- m:fdf73599e2 -->

