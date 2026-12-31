# AlertaSolar — Public Version History


*Distribution:* Versioned standalone `.html` files in the [repository root](./) · [README](README.md)

This log records *publicly published versions*, starting with the original public version. Earlier development builds and intermediate versions between public releases are internal and are not recorded here.

---

## 6.48 — 2026-12-30

* Fixed some bugs.

---

## 6.47 — 2026-12-27

*Distribution:* [English-language standalone HTML (historical commit)](https://github.com/CEF-SOLAR/SOLARALERT/blob/54dba795a5d7a2fd64cb748d025900708fbaac1b/AlertaSolar_V6_EN_6.47.html) · [Run online](https://cef-solar.github.io/SOLARALERT/launch.html).
*Status:* Public update (incorporates intermediate development builds 6.32–6.46).

### Added and improved

* **Solar 3D / Solar Disk Monitor:** Close-up solar imagery below 1 AU, solar halo, camera inclination guide and the 7.25° axial-tilt indicator. The 3D selector offers all 25 Solar Disk Monitor options: 19 full-disk image channels can be projected spherically; six original-geometry products open in the scientific detail viewer. Image descriptions, source/observation labels, loading status, a bounded shared preview cache and exact-frame handoff to the detail view are retained. The automatic default image or its backup is restored after crossing 1 AU and returning.
* **Coronal holes:** Shared NOAA synoptic-map analysis between the solar detail viewer and 3D projection; pending, unavailable and no-confirmed-trace states are distinguished. Contours remain approximate.
* **Regional INTERMAGNET chart:** Removes redundant proximity classifications from the legend; the detailed station summary retains English NEARBY/REGIONAL classifications.

### Fixed

* **Solar Disk Monitor request scheduling:** Removes the internal shared four-requests-per-minute quota, global serial transport queue and associated queue notice. Independent requests no longer wait for the shared quota. Resource-level deduplication, the 15-minute scheduled checks, bounded caching, cancellation and progressive retry after failures are preserved. Archive sequences retain their separate pacing.

### Validation and scope

* Controlled sandbox tests verified independent request starts, cancellation, deduplication, retries and solar-visualization regressions; all 16 scripts parsed. The 15 scripts outside the Solar Disk Monitor are byte-identical to internal build 6.46. Real provider availability, live imagery and physical handset delivery must be verified independently. No new numerical P-DBM accuracy claim is made.

---

## 6.31 — 2026-12-24

*Distribution:* [English-language standalone HTML (historical commit)](https://github.com/CEF-SOLAR/SOLARALERT/blob/843c0cef2b7858db10e17472312ebd24527da78d/AlertaSolar_V6_EN_6.31.html) · [Run online](https://cef-solar.github.io/SOLARALERT/launch.html).
*Status:* Public update (incorporates intermediate development builds 6.26–6.30).

### Added and improved

* **Solar 3D / Solar Disk Monitor:** Earth-facing spherical projection of current solar imagery on zoom, with alternate-source fallback and background image preloading and 15-minute refresh. The observation timestamp and source remain identified; the unobserved hemisphere is modeled rather than presented as a real observation.
* **Coronal holes:** Improved recognition of small hatched coronal-hole outlines in the NOAA synoptic drawing.
* **Coronagraph analysis:** Automated projected-speed estimation when the available sequence and calibration support it; insufficient tracking evidence must not produce a misleading estimate. Existing original, running-difference and base-difference views remain available.

### Fixed

* **Automatic mobile PUSH:** Audited all 17 programmed notification families. Eligible events are retained while phone confirmation is pending; distinct NOAA bulletins are not discarded by pacing; retry and deduplication logic preserve eligible pending messages across reloads. Publication backoff respects server limits, and L1 recovery messages require an accepted degradation event. Existing station identity, pairing, operator preferences and publisher are preserved.

### Validation and scope

* All 17 notification families exercised in an isolated test environment with a simulated publisher. A full-HTML Chromium test also exercised NOAA bulletin polling, pending confirmation, HTTP 429 recovery and reload deduplication. Receipt of the next real automatic alert on a physical handset remains to be verified; publication acceptance alone does not confirm device delivery.
* Preserves standalone HTML distribution and the existing scientific engines; no adaptive P-DBM model or new solar-axis angle visualization is included in this release.

---

## 6.25 — 2026-12-22

*Distribution:* [English-language standalone HTML](https://github.com/CEF-SOLAR/SOLARALERT/blob/659ab28678867f55e7ed3b5e769ba14e3f62bb48/AlertaSolar_V6_EN_6.25.html) · [Run online](https://cef-solar.github.io/SOLARALERT/launch.html).
*Status:* Public update.

### Changed

* **Mobile PUSH notifications:** Publication now uses a shared, rate-limited Netlify backend, which submits notifications to ntfy.sh using the supported server-side publishing method. No separate installation or Netlify account is required for operators. The application remains a single standalone HTML.
* **Station identity and activation:** Preserves the existing HELIO-SAT group across version updates within the same browser profile and origin. If browser storage is lost or the origin changes, the existing group can be restored from the phone. A one-time phone confirmation binds the station to the publisher; publication receipts and duplicate suppression are verified by the backend.
* **PUSH pairing:** Both QR codes are aligned, Android and iPhone pairing instructions are supported, and unnecessary JSON export controls have been removed from the PUSH panel. Android receipt has been confirmed on a physical device; physical iPhone receipt and sound remain to be tested.

### Fixed

* **NOAA Solar Disk Monitor:** Recovers faint, hatched coronal-hole outlines using complementary contrast thresholds, contour stability checks, observed stroke support and duplicate rejection. The original NOAA drawing dated 2026-12-21 15:39 UTC now yields the previously missed central CH 20 and northern polar CH, preserving the southern polar contour. Five historical drawings retained their exact previous contours.
* **Local PUSH transport:** The publisher accepts standalone file, loopback (localhost/127.0.0.1/IPv6 loopback), and official GitHub Pages origins while retaining station authorization. Improved reporting of transport, HTTP and publisher failures.

### Operational and scientific scope

* The shared free publisher has a protective limit of 160 outgoing attempts per UTC day, including at most 25 new confirmation attempts, across all stations. An ntfy publication receipt does not prove phone delivery or sound. Mobile notices are complementary, not a sole critical alarm channel.
* Digitized CH contours remain approximate candidates from the NOAA drawing; wider validation across future handwritten maps is necessary. The 15-minute image source check and core HMI and scientific modeling logic are preserved.

---

## 6.20 — 2026-12-20

*Distribution:* [English-language standalone HTML (historical commit)](https://github.com/CEF-SOLAR/SOLARALERT/blob/f9e811a7af7adde4f1a74c73fe778592f36fc23b/AlertaSolar_V6_EN_6.20.html) · [Run online](https://cef-solar.github.io/SOLARALERT/launch.html).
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
