# AlertaSolar — Public Version History

*Author and project director:* Carlos Eduardo Francheri — Geologist · Independent SCADA developer specializing in solar photovoltaic energy  
*Distribution:* Versioned standalone `.html` files in the [repository root](./) · [README](README.md)

This log records *publicly published versions*, starting with the original public version. Earlier development builds were internal and are not recorded as prior public versions.

---

## 5.60 — 2026-11-28

*Distribution:* English-language standalone AlertaSolar HTML, version 5.60, uploaded directly to the repository root.  
*Status:* Public update.

### Added
- **Coordinate input formats (Initialization UI):** Added dual-format coordinate entry for the observation/control point, supporting both Decimal Degrees (DD) and Degrees, Minutes, and Seconds (DMS) with explicit North/South (N/S) latitude and East/West (E/W) longitude selectors.
- **Amateur Radio (HF) diagnostic charts:** Added two tactical charts for HF radio operators, providing situational awareness on ionospheric/HF band propagation conditions and solar-driven radio blackout/absorption impact.

### Changed
- **3D Heliospheric Spacecraft Positioning (Educational):** Updated the 3D visualization for Solar Orbiter (SolO), Parker Solar Probe (PSP), and STEREO-A to refresh orbital positions on an hourly cadence (1-hour interval), rendering them with realistic proportional scaling relative to their actual spatial positions.

### Fixed
- **Educational CME simulation arrival velocity at L1:** Fixed a bug where simulated educational CMEs retained their theoretical initial launch speed (at 21.5 solar radii, R☉) upon reaching L1. Fast simulated CMEs now properly reflect drag-induced deceleration, yielding a realistically lower arrival speed at L1.
- **General stability:** Resolved minor UI and internal logic bugs.

---

## 5.50 — Initial public version

*Distribution:* English-language standalone AlertaSolar HTML, version 5.50, uploaded directly to the repository root.  
*Status:* Original public version; not an update or correction of a previously published version.

This entry establishes the first public baseline. It deliberately lists *no additions, fixes or changes relative to prior unpublished builds*. Features, data sources and scientific limitations are presented in [README.md](README.md) and should be assessed against the distributed HTML.