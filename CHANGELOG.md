# Changelog / 変更履歴

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/), and the project uses [Semantic Versioning](https://semver.org/).

## [0.4.0] - 2026-12-23

### Added
- Check of the excited-state symmetry labels printed by Gaussian, which can be wrong for excitations between degenerate orbitals. Labels are re-derived from the log alone (Cnv, Dn, Dnh, Dnd with n = 3–6) and shown next to the printed ones, with the basis of the assignment. States that cannot be settled are listed with their candidates.
- CSV columns for the checked label and its basis.

## [0.3.0] - 2026-12-16

### Added
- Adjustable arrow colours, lengths (μ and m separately) and width in the transition dipole view, with a reset button. The settings are also used for PNG export.

## [0.2.0] - 2026-12-09

### Added
- Visualisation of transition dipole moments: rotatable 3D molecular view with an arrow for the selected state (degenerate states shown together), components and magnitude (a.u. / Debye), view presets, and PNG export.
- Optional magnetic transition dipole moment (dashed arrow), with the angle between μ and m, magnitudes in cgs units and the rotatory strengths from the output.
- A state can also be selected by clicking a row of the transition table.
- Optional CD spectrum (velocity or length gauge) with PNG / SVG / CSV export.
- Dissymmetry factor g of each transition, shown with the rotatory strength in the transition table and its CSV.
- Selectable columns for the transition-table CSV, including R, g and transition-moment data.

### Fixed
- The calculation-block selector was visible even when the file had only one block.

## [0.1.0] - 2026-11-16

First tagged release.

### Features
- Read the TDDFT output (`.out` / `.log`) of Gaussian in the browser (nothing is uploaded).
- Transition table with energy, wavelength, oscillator strength, symmetry and major / minor orbital contributions (closed shell and open shell).
- Calculation details: route, functional, basis set, solvent, charge, multiplicity, energies, termination status, etc.
- UV-Vis spectrum: Gaussian / Lorentzian band, x axis in nm / eV / 10³ cm⁻¹, left / right edge, FWHM, reversed x axis, y-axis maxima, figure size and font sizes.
- Download: transition table (CSV), spectrum (PNG / SVG / CSV).
- Japanese / English interface.
- Range is adjusted automatically each time a file is loaded; the range includes every transition regardless of its oscillator strength.
- Wrapped route lines of Gaussian output are joined correctly.

