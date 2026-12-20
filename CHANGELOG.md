# AlertaSolar — Public Version History


*Distribution:* Versioned standalone `.html` files in the [repository root](./) · [README](README.md)

This log records *publicly published versions*, starting with the original public version. Earlier development builds and intermediate versions between public releases are internal and are not recorded here.

---

## 6.20 — 2026-12-20

*Distribution:* [English-language standalone HTML](AlertaSolar_V6_EN_6.20.html) · [Run online](https://cef-solar.github.io/SOLARALERT/launch.html).
*Status:* Public update.

### Added

* **Solar Disk Monitor:** NOAA synoptic drawing with its original date-and-time panel, active-region and coronal-hole overlays, and solar imagery controls.
* **CME coronagraph sequences:** On-demand recent and archived observations for SOHO/LASCO C2 and C3 and GOES/CCOR-1. The viewer preserves source observation times and provides playback, running difference, and a selectable base difference.
* **Coronagraph measurement:** Relative brightness changes, projected position angles, and approximate projected radial speed for compatible registered frames.

### Scientific scope

* Difference maps support visual examination of CME development. Assessing Earth impact also requires the source and observing geometry and the corresponding DONKI and WSA–ENLIL analyses.

---

## 5.69 — 2026-12-02

*Distribution:* English-language standalone AlertaSolar HTML, version 5.69, uploaded directly to the repository root.
*Status:* Public update.

### Changed

* **NTFY Notification System:** Introduced persistent, email-independent station identifiers with redundant localStorage and IndexedDB storage and automatic software-update notifications.
* **PUSH Configuration and QR Pairing:** New-group notices appear only when opening the PUSH panel. Clarified installation and subscription instructions, and aligned and centered both QR codes.

---

## 5.67 — 2026-11-30

*Distribution:* English-language standalone AlertaSolar HTML, version 5.67, uploaded directly to the repository root.
*Status:* Public update.

### Added

* **3D Visualization (`ENLIL: SCHEMATIC EXTENSION`):** Added a dedicated schematic projection plane and HUD label (`IMPACT FORECAST / NOT MODEL GEOMETRY`) for events where the NASA DONKI geometric cone does not intersect Earth, yet NASA WSA-ENLIL 3D forecasts a shock/flank arrival (*glancing blow*).
* **Strict Model Separation:** Preserves the true 3D trajectory of the DONKI cone and keeps the 1D P-DBM engine strictly at `N/A (NO DONKI CONE INTERSECTION)`, avoiding synthetic arrival times while displaying the official ENLIL countdown and risk window.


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
