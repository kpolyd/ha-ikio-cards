# Ikio changelog

## [1.1.4](https://github.com/kpolyd/ha-ikio-cards/compare/v1.1.3...v1.1.4) (2026-12-07)


### Bug Fixes

* **electricity:** keep distribution visible when device power is unavailable ([ecbdbc2](https://github.com/kpolyd/ha-ikio-cards/commit/ecbdbc23ef3bc9c2f168b64ee69e7bf140c81a2a))

## [1.1.3](https://github.com/kpolyd/ha-ikio-cards/compare/v1.1.2...v1.1.3) (2026-11-21)

### Documentation

* Remove outdated namespace migration instructions and references to the former project name. Keep the upgrade instructions for current Ikio installations.

## [1.1.2](https://github.com/kpolyd/ha-ikio-cards/compare/v1.1.1...v1.1.2) (2026-11-21)


### Bug Fixes

* **distribution:** include the Ikio MIT license with downloads ([5486a2c](https://github.com/kpolyd/ha-ikio-cards/commit/5486a2ca3eb1650eac70effaab4004aa90584314))

## [1.1.1](https://github.com/kpolyd/ha-ikio-cards/compare/v1.1.0...v1.1.1) (2026-11-21)


### Bug Fixes

* **lights:** show friendly names without device context ([be12459](https://github.com/kpolyd/ha-ikio-cards/commit/be1245949fcd94d148df21bf33f4344cb0f10ea1))

## [1.1.0](https://github.com/kpolyd/ha-ikio-cards/compare/v1.0.0...v1.1.0) (2026-11-15)


### Features

* **home-3d:** add a compact sun graph and one-row controls ([4f0dd33](https://github.com/kpolyd/ha-ikio-cards/commit/4f0dd338a71021887a0b1137715005c68334cc02))


### Bug Fixes

* **dehumidifier:** use a five-point fallback humidity step ([2dda9ef](https://github.com/kpolyd/ha-ikio-cards/commit/2dda9eff1fffec071d155a43d226747fb4afd604))

## [1.0.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.26.1...v1.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* **config:** composite cards no longer support custom header actions. Supported card actions ignore alternate entity targets and use their own configured entity.
* **electricity:** cycle_start_entity, cycle_end_entity and forecast_minimum_hours are retired. Cycle dates now require cron or a label override.

### Features

* **alarmo:** show people at home and refine bypass interaction ([78acf00](https://github.com/kpolyd/ha-ikio-cards/commit/78acf00d824a32e5203dee8ca6bbb8a49f0dfd92))
* **config:** simplify editors and bind actions to card entities ([6f62a92](https://github.com/kpolyd/ha-ikio-cards/commit/6f62a9257385434f540fafd71c6720caed52bb52))
* **electricity:** add dynamic energy readings and organised billing settings ([d7cc314](https://github.com/kpolyd/ha-ikio-cards/commit/d7cc31416da39947c4f16c347315d2258d25e278))
* **mini-graph:** add secondary history, sampling and static colour ([dbc3fd4](https://github.com/kpolyd/ha-ikio-cards/commit/dbc3fd496c31f68c99c1fe16fa692699f71edfe4))


### Bug Fixes

* **weather:** keep forecast labels inside chart bounds ([f004ba7](https://github.com/kpolyd/ha-ikio-cards/commit/f004ba7d434a38ac4e339caf82ac6b809998ba28))

## [0.26.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.26.0...v0.26.1) (2026-11-02)


### Bug Fixes

* **editor:** keep invalid field drafts in the visual editor ([ec10026](https://github.com/kpolyd/ha-ikio-cards/commit/ec10026d7e986d98d883b15a79fab99bc349598c))

## [0.26.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.25.0...v0.26.0) (2026-11-02)


### Features

* **mini-graph:** add compact primary and secondary readings card ([ce857d8](https://github.com/kpolyd/ha-ikio-cards/commit/ce857d8986202b0f794cdb244297496e07eea5d3))


### Bug Fixes

* **demo:** enclose the 3d room with a door and window ([e921619](https://github.com/kpolyd/ha-ikio-cards/commit/e92161953fb1207cc3b4ef92eaf68250b0bfdfd2))

## [0.25.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.24.0...v0.25.0) (2026-11-01)


### ⚠ BREAKING CHANGES

* **graph:** Appliances and Camera cards are no longer registered. Remove or replace their dashboard entries before upgrading.

### Features

* **graph:** simplify charts and remove retired cards ([d24016d](https://github.com/kpolyd/ha-ikio-cards/commit/d24016dc222e00b40b0cf7217a6fa93cc0dad385))

## [0.24.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.23.1...v0.24.0) (2026-11-01)


### Features

* **cards:** configure tap and hold actions for any entity ([51b034e](https://github.com/kpolyd/ha-ikio-cards/commit/51b034ee43054719a0349edd7e34452a73a95f4d))


### Bug Fixes

* **actions:** cancel trailing clicks after entity remapping ([b188b54](https://github.com/kpolyd/ha-ikio-cards/commit/b188b5487286e5c84d41627530f0f9ce01825e35))
* **editor:** preserve focus while clearing configuration fields ([d488728](https://github.com/kpolyd/ha-ikio-cards/commit/d488728a0f6622b971a521f590f2e7a614043100))

## [0.23.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.23.0...v0.23.1) (2026-10-31)


### Bug Fixes

* **chip:** allow light entities in cards and badges ([6637030](https://github.com/kpolyd/ha-ikio-cards/commit/66370302916679fce4f29963e13919a8e667486e))
* **chip:** colour shared icons by entity status ([c38d17f](https://github.com/kpolyd/ha-ikio-cards/commit/c38d17f04b8ea7dd2c4fb1a0ae35af731f1786a6))

## [0.23.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.22.1...v0.23.0) (2026-10-31)


### Features

* **climate:** add flat climate and dehumidifier controls ([2eed165](https://github.com/kpolyd/ha-ikio-cards/commit/2eed1655a90c3c0c5edf1ff29cdd853c83d2381c))


### Bug Fixes

* **electricity:** keep tariff markers within existing padding ([33bfbe0](https://github.com/kpolyd/ha-ikio-cards/commit/33bfbe03ea230b1cdddb6162e8ed771d56c5ab29))
* **ui:** refine HA active tiles and light indicators ([3661604](https://github.com/kpolyd/ha-ikio-cards/commit/3661604fe395e0c45f7995894e48d29392500cfd))

## [0.22.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.22.0...v0.22.1) (2026-10-31)


### Bug Fixes

* **electricity:** match tariff colours to graph palette ([312a14a](https://github.com/kpolyd/ha-ikio-cards/commit/312a14aebaf78ff93a7f6bc5cf220849ce0a9eb4))

## [0.22.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.21.2...v0.22.0) (2026-10-31)


### Features

* **electricity:** add tariff chart and shaded power history ([53f4c27](https://github.com/kpolyd/ha-ikio-cards/commit/53f4c274f7e664daf17cc3d21c42c84852062298))

## [0.21.2](https://github.com/kpolyd/ha-ikio-cards/compare/v0.21.1...v0.21.2) (2026-10-31)


### Bug Fixes

* **cards:** allow switch chips and enlarge entity icons ([54e163a](https://github.com/kpolyd/ha-ikio-cards/commit/54e163a5b465a7d96f6e1c1223b250db5cf5db19))

## [0.21.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.21.0...v0.21.1) (2026-10-30)


### Bug Fixes

* **cards:** support people, live server IP and visible chip names ([8d6b7b8](https://github.com/kpolyd/ha-ikio-cards/commit/8d6b7b8501839c8c4791a506914acc7b8dbe0021))

## [0.21.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.20.0...v0.21.0) (2026-10-30)


### Features

* **editor:** standardize declarative configuration across all cards ([7ca2b62](https://github.com/kpolyd/ha-ikio-cards/commit/7ca2b62163b81efeca8db834b86a10ea34ed8706))
* **system:** unify bordered chips and add server IP ([ae5ad9c](https://github.com/kpolyd/ha-ikio-cards/commit/ae5ad9c75705d8d6527572e3c0c167aedc6b6970))

## [0.20.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.19.0...v0.20.0) (2026-10-30)


### Features

* **battery:** add automatic battery card and replacement summary ([5f0969c](https://github.com/kpolyd/ha-ikio-cards/commit/5f0969ca2b0d7b04fc7afdd70aca84920e001af8))
* **chip:** add compact surface with optional name and icon ([e209e85](https://github.com/kpolyd/ha-ikio-cards/commit/e209e850e7b46aa15d1834a4cb47df5bba0aafc3))

## [0.19.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.18.0...v0.19.0) (2026-10-29)


### Features

* **entity:** add single entity card and enforce editor appearance contract ([586b559](https://github.com/kpolyd/ha-ikio-cards/commit/586b55978a401fb29826770a8fcd3696aa74f184))

## [0.18.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.17.1...v0.18.0) (2026-10-29)


### Features

* **lights:** add compact colour and brightness indicators ([560a381](https://github.com/kpolyd/ha-ikio-cards/commit/560a381813453e0a2a85efce45311b0efb8e4476))

## [0.17.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.17.0...v0.17.1) (2026-10-28)


### Bug Fixes

* **home-3d:** preserve semantic badge colours in HA themes ([2708565](https://github.com/kpolyd/ha-ikio-cards/commit/2708565923bd0c9f4b365d282459de6543d79796))

## [0.17.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.16.0...v0.17.0) (2026-10-28)


### Features

* **home-3d:** add externally configured viewer with Ikio themes ([cfaa6fa](https://github.com/kpolyd/ha-ikio-cards/commit/cfaa6fa58f08a8370892da2baaccd8c3f03dcec2))

## [0.16.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.15.3...v0.16.0) (2026-10-28)


### Features

* **weather:** add compact forecast card and restore light state colours ([9e1583e](https://github.com/kpolyd/ha-ikio-cards/commit/9e1583e2c8f7a8f087acac0ee6d280af4e423e13))

## [0.15.3](https://github.com/kpolyd/ha-ikio-cards/compare/v0.15.2...v0.15.3) (2026-10-28)


### Bug Fixes

* **cards:** correct controls and history updates while reducing render work ([fb7f349](https://github.com/kpolyd/ha-ikio-cards/commit/fb7f34905fab7087b7382aa2d2a74d3beba832e8))

## [0.15.2](https://github.com/kpolyd/ha-ikio-cards/compare/v0.15.1...v0.15.2) (2026-10-28)


### Bug Fixes

* **ui:** limit subtle haptics to accepted command buttons ([1fe8409](https://github.com/kpolyd/ha-ikio-cards/commit/1fe8409a1cb30a6fd631785db802d957b04808fd))

## [0.15.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.15.0...v0.15.1) (2026-10-28)


### Bug Fixes

* **system:** avoid entity formatting for anonymous network graph ticks ([9f0ece6](https://github.com/kpolyd/ha-ikio-cards/commit/9f0ece6050c3e4a01ba51a5d279e8922b39121c7))

## [0.15.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.14.1...v0.15.0) (2026-10-28)


### Features

* **ui:** add action haptics and automatic network rate units ([36d7d39](https://github.com/kpolyd/ha-ikio-cards/commit/36d7d391d8e20ee4e72f5a2139d9c91215e598ba))

## [0.14.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.14.0...v0.14.1) (2026-10-28)


### Bug Fixes

* **router:** keep precision labels readable on narrow cards ([e5be9a3](https://github.com/kpolyd/ha-ikio-cards/commit/e5be9a3950bde70a1b5cfaafbcf5576a3d04e850))
* **router:** respect sensor display precision and rate units ([c800606](https://github.com/kpolyd/ha-ikio-cards/commit/c8006067e36b193d3a8668a3c5e1c1b3f24f1a39))
* **router:** show quality and SNR with reported radio units ([806ca0c](https://github.com/kpolyd/ha-ikio-cards/commit/806ca0cc2ad0f0fe484c497f6be57992ff14123f))

## [0.14.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.13.1...v0.14.0) (2026-10-28)


### Features

* **router:** add configurable router status and traffic card ([5ca30d5](https://github.com/kpolyd/ha-ikio-cards/commit/5ca30d5ac4012dff7f86049c6f8afc8c027ac8ba))

## [0.13.1](https://github.com/kpolyd/ha-ikio-cards/compare/v0.13.0...v0.13.1) (2026-10-27)


### Bug Fixes

* **cards:** restore vacuum themes and tighten device power spacing ([1851bee](https://github.com/kpolyd/ha-ikio-cards/commit/1851bee6fa0376d6ce22947abf243d900ee54743))

## [0.13.0](https://github.com/kpolyd/ha-ikio-cards/compare/v0.12.0...v0.13.0) (2026-10-27)


### ⚠ BREAKING CHANGES

* **media:** remove More controls and retire more_controls, backlight_entity and shortcuts while preserving other media settings.
* **vacuum:** remove name, appearance, battery/status overrides, missions and maintenance settings; retain the vacuum entity and HA layout metadata.

### Features

* **media:** compact the card and feather background artwork ([8e8a94e](https://github.com/kpolyd/ha-ikio-cards/commit/8e8a94e31a23919dc6427228aa0845a525a83165))
* **vacuum:** simplify the card with an animated cleaning icon ([e1adc70](https://github.com/kpolyd/ha-ikio-cards/commit/e1adc70a87ada5ce1f045a82dbd49af05d232170))


### Bug Fixes

* **ci:** automate changelogs and release preparation from conventional commits ([be9ad0b](https://github.com/kpolyd/ha-ikio-cards/commit/be9ad0b300f6e663b546b4d578b174a87139c96c))
* **ci:** avoid duplicate changelog entries from merge messages ([a040c67](https://github.com/kpolyd/ha-ikio-cards/commit/a040c677ccbae8f804866ec7aba3109c91e7d4a4))
* **graphs:** align device sparklines and network time labels ([894c189](https://github.com/kpolyd/ha-ikio-cards/commit/894c189246778dc7539b8186c45e4b302327b47f))

## 0.12.0 — Compact Media redesign

- Place transport controls beside the currently playing title, over automatic background artwork with a readability overlay. Keep the progress bar inside the artwork section and use the normal surface when artwork is missing or fails.
- Replace the volume slider with a joined minus / stacked speaker-and-percentage mute / plus control. Add configurable percentage-point steps and native step-only volume support; preserve unknown/zero values and backend-confirmed feedback.
- Hide source, volume and the empty controls row while off. Keep independent power readings and extra controls available.
- Replace the fixed backlight and shortcut settings with a repeatable, reorderable More controls list of entity/name entries for lights, switches, scenes and scripts. Migrate existing entries automatically; remove Show artwork.
- Preserve English/Greek UI, device capabilities, native entity details, focus/seek drafts, errors and timer cleanup. Add original simulated artwork to the versioned demos.

## 0.11.0 — Dehumidifier card

- Add Ikio Dehumidifier with the approved compact target-humidity semicircle, native device modes, off/on controls, independent current humidity and whole-watt power readings, optional tank-full warning and collapsed fan-speed settings.
- Configure every field through the visual editor; follow Home Assistant language with bundled English and Greek strings. Keep integration mode labels and service values unchanged.
- Use the standard chevron for Climate device-settings expansion, preserving its existing controls and layout.
- Include the thirteenth card in the HACS bundle, manual package and versioned interactive previews.

## 0.10.1 — Standard release tags and HACS verification

- Publish releases as `vX.Y.Z` so GitHub can recognize the standard version format. Preserve existing `ikio-v` releases and tags.
- Verify that the published version is the first stable release returned to HACS, with bounded retries for indexing delays. Re-running publication verifies existing standard releases without modifying them.
- Keep card functionality unchanged; includes the English/Greek translations and electricity demo improvements from 0.10.0.

## 0.10.0 — English/Greek translations and realistic electricity demos

- Follow the Home Assistant user language across all twelve cards, the Chip badge and visual editors. Bundle English and Greek catalogs locally; use English for missing translations, unsupported languages and demo defaults.
- Add a documented JSON-catalog contribution process, regional-language fallback, complete-message interpolation and plural forms. Validate catalog registration, key coverage and placeholders in CI tests. Preserve configured names, integration options, state comparisons and service payloads. Allow long translated labels to wrap without changing the card layouts.
- Replace only the electricity demo history with a deterministic household profile spanning 165–3,591 W, showing the existing power-colour gradient without synthetic gaps. Keep device histories, live totals and untracked power consistent; actual card history/gap handling is unchanged.

## 0.9.0 — Focused Climate, Chip badge and live Alarmo activity

- Stream new Alarmo activity over the existing HA connection, preserving paginated history and falling back to incremental polling if streaming is unavailable.
- Make the shared Ikio Chip available as a native dashboard badge with the same visual editor.
- Redesign Climate around one climate entity per card, a compact target-temperature semicircle, mode colours and a segmented mode selector. Add optional current/humidity/power readings, larger temperature steps, visibility toggles and select/number position bindings. Remove fridge and fixed standalone humidity/fan slots; migrate existing climate power bindings.
- **Migration:** Climate now accepts only `climate.*` devices. Existing climate/sensor bindings remain and climate power migrates automatically; old humidifier/fan-only configurations need a climate entity. The separate humidity card will be designed later.
- Record the standing requirement for generic card designs and approval of both mock and configuration before implementation.

## 0.8.1 — Centered, tighter Server Monitor chips

- Center Extra readings chips in Server Monitor, including each wrapped row.
- Reduce their padding from 5 px / 10 px to 4 px / 8 px while retaining 44 px touch targets. Standalone Chip card styling is unchanged.

## 0.8.0 — Sensor chips and compact Server Monitor

- Add Ikio Chip: a standalone sensor card with native icon, optional name, stacked name/value, shared themes and tap/hold entity details.
- Reuse that chip in Server Monitor’s Extra readings above CPU/RAM/Disk rings. Configure any number of sensor/name rows; the former DB Size binding migrates automatically and remains removable through the editor.
- Replace tall service blocks with compact tiles: two per row on mobile and three on wider cards, with concise status indicators and optional power/restart controls. Preserve native details, disabled/pending states and inline restart confirmation.
- Extend HACS delivery, manual packages and versioned previews to all twelve cards.

## 0.7.1 — Compact, incremental Alarmo activity

- Keep activity in a scrollable region showing roughly 5–6 normal entries, with natural height for shorter lists and a subtle scrollbar.
- Load older activity near the bottom in batches of 20. Search progressively older time ranges and reuse cached events instead of downloading the entire configured history upfront.
- Refresh only new time ranges, preserve the reader’s position, retain loaded history across visibility pauses, and deduplicate overlapping boundaries.
- Preserve user attribution, avatars, native icons and entity details. No configuration changes are required.

## 0.7.0 — Alarmo area groups and activity timeline

- Group Alarmo sensor alerts by Home Assistant area with compact, wrapping chips and native sensor icons. Preserve bypassed/unavailable alerts and entity details.
- Add optional always-visible sensor activity, automatically including the alarm panel and monitored sensors. Show recorded states, date/time with seconds, area, and user name/avatar when available. Configure Show activity and an optional 1–168 hour window (default 24).
- Refresh activity every minute while visible, stop requests when disabled/hidden, and show explicit empty/error states. Render at most 200 recent events.
- Define the collection version only in ikio/package.json; private workspace manifests and local dependencies no longer repeat release versions.

## 0.6.4 — Server capacity display and graph precision

- Restore compact Server Monitor RAM/disk used / total captions, deriving total from used + remaining when needed. Round these capacities and RAM/disk percentages to whole numbers without changing calculations or thresholds.
- Show at most one decimal on network min/max graph labels. Other readings retain their existing precision.

## 0.6.3 — Server storage and network extrema

- Server Monitor accepts used + remaining memory/disk sensors, with automatic utilization and visual editor support. Existing percentage and total sensors remain supported.
- Add network graph minimum/maximum labels, readable rate units and subtle dashed guides based on the visible download/upload history.

## 0.6.2 — Theme-matched chart palette

- Apply the approved softer mint-to-orchid palette to Electricity history, device/Untracked sparklines and the Graph card. Use deeper hues in light mode and follow live Home Assistant theme changes.
- Match Server Monitor traffic to the chart palette with mint download and orchid upload; retain solid/dashed series, scales and history gaps.

## 0.6.1 — Automated card previews

- Generate actual compiled-card galleries, screenshots and PR comparisons in CI. Gate releases on immutable versioned preview publication and link exact-version screenshots from the README.

## 0.6.0 — Card names and YAML migration

- Breaking: rename Light to Lights, Energy to Electricity, Drive to Vehicle, Security to Alarmo, System to Server Monitor, Comfort to Climate, Cleaning to Vacuum and Appliance to Appliances. Rename their custom element/editor IDs, workspace packages, source directories and individual bundle filenames. Media, Camera and Graph retain their identifiers.
- Update dashboard YAML types and individual resource URLs using the migration table. Existing entity bindings and card settings stay the same.

## 0.5.14 — System network history gaps

- Fix System network history losing valid intervals before unknown/unavailable readings. Preserve zero and nonzero intervals up to the exact gap boundary, including after downsampling, without filling missing data.

## 0.5.13 — Energy section separator

- Separate the main power history from individual device readings with the same thin divider, colour and compact spacing used above the distribution rings. Show it only when device readings exist; add no extra heading or empty row.

## 0.5.12 — Live Energy distribution rings

- Add optional cron-based billing cycles using Home Assistant's timezone, only for inclusive displayed period labels, with automatic reset-boundary rollover. Energy, bill and forecast values and validity rules remain sensor-driven. Existing timestamp bindings remain compatible.
- Add optional compact double rings beneath the Energy device grid: areas on the inner ring and devices in shades of their area's colour on the outer ring. Keep the existing card layout unchanged.
- Label devices directly with fine leader lines. Tap a device or area to inspect its whole watts in the centre; tap again or the centre to restore total. Preserve keyboard navigation, live selection and native details on hold.
- Reuse existing sensors and Home Assistant area assignments. Keep untracked consumption separate from smaller devices grouped into Other, conserve total power and report missing or inconsistent readings honestly.
- Enable through **Show labelled power distribution rings** in the visual editor and confirm that selected device circuits do not overlap. The graph defaults off and is normally 184 px tall, growing only to keep crowded labels readable.

## 0.5.11 — Ikio branding

- Add the approved house-and-dashboard tile logo to the repository and README displayed in GitHub and HACS details.
- Document the logo and HACS branding limitations. Ikio remains a dashboard card repository.

## 0.5.10 — System network history and status dots

- Request the initial network state and all recorded updates for the previous 30 minutes, including repeated values and attribute changes. Keep genuine missing history blank.
- Use the uptime sensor for the online indicator when no legacy availability binding exists: green for valid uptime, red for unavailable/offline, and neutral for unknown or invalid values.

## 0.5.9 — System details cleanup

- Remove the redundant Last 30 min heading above network readings, retaining the graph axis labels.
- Fix expanded System details: keep a single chevron, remove the duplicate heading and omit the extra divider for database-only details.
- Remove the Availability entity selector from the System editor, preserving existing bindings for compatibility.

## 0.5.8 — System mock fidelity and automatic setup

- Remove configurable metric thresholds. System warning/error limits are fixed at 70/85 and take precedence over old threshold configurations.

- Bring System proportions closer to the approved mock with responsive rings, a chevron footer and database details inside the collapsed section.
- Detect System availability and uptime formats automatically; remove the two interpretation settings from the editor while accepting legacy configurations.

## 0.5.7 — Compact cards and system overview

- Replace System usage bars with compact CPU/RAM/disk rings; show system temperature and adaptive uptime in the header. Replace standalone RX/TX values with a shared 30-minute Download/Upload history plot, explicit rate-unit conversion, batched bounded loading and missing-data gaps. Preserve thresholds, capacities, availability priority and native details.

- Tighten the seven redesigned cards after mock feedback: group readings/controls, reduce header and section overhead, use inline field labels, remove the oversized camera placeholder and duplicate single-series legend, and retain readable text and touch targets.

- Redesign Comfort, Media, Cleaning, Appliance, System, Camera and Graph using opt-in styles, visible settings labels, clearer hierarchy and inline disclosures. Keep Light, Energy, Drive and Security unchanged.
- Replace Appliance manual-on and System restart dialogs with inline consent; bound Camera live-view loading and ignore late requests. Add interactive mocks for all seven cards.

- Document Ikio's design approach, protected reference cards and a source-informed review of the remaining seven cards. Add advisory UI UX Pro Max guidance to the contributor workflow; no remaining-card redesign is implemented yet.
- Make Drive metric/status icons and values slightly smaller. Use the palette’s softer mint green for locked/closed status text and icons, with a matching darker green in light mode.

## 0.5.6 — Collapsible alarm sensor details

- Collapse Security sensor details by default. Tap the count/status summary to expand or collapse sensor names and HA icons; keep live alert counts, bypass consent and the PIN pad visible.

## 0.5.5 — Live alarm countdown and reliable sensor loading

- Show a live exit/entry countdown and shrinking progress ring synchronized with Alarmo. Use coral for delay indicators, preserve amber open-sensor warnings and green confirmed armed states. Keep the inline PIN pad and wait for backend state confirmation when the timer expires.
- Reduce the Security header shield to 32 px within the existing circle.
- Preserve discovered Alarmo sensors when hiding the card, restart interrupted discovery on return, and restore subscriptions without waiting for a sensor update. Time out unanswered discovery after five seconds and retry in the background instead of leaving the loading message indefinitely.

## 0.5.4 — Automatic Alarmo sensors and clearer Energy totals

- Draw device sparklines as held values with steps at recorded updates, preventing sparse history from fabricating gradual ramps. Preserve missing-data gaps.

- Discover enabled sensors from Alarmo automatically for the selected area/master, with full friendly/device names, live HA icons, configuration updates and lifecycle cleanup. Optional card sensor rows remain extras/fallback.
- Arm Home/Away in one tap when no PIN is required. The bypass checkbox supplies explicit consent without a separate confirmation screen; required PINs and exit delays remain.
- Show Alarmo rejection reasons immediately and cancel the pending timeout. Treat failed/empty sensor discovery as unknown, never a green all-clear.
- Reduce Drive metric/status icons further to 24 px, or 20 px on narrow cards.
- Right-align estimated bill/forecast labels and values. Display Day/Night/Total energy to one decimal with a small kWh suffix on each value, retaining full calculation precision.

## 0.5.3 — Finer graphs and smaller vehicle details

- Reduce device and Untracked sparkline strokes from 1 px to 0.8 px, retaining the main graph line, shared colour thresholds and automatic vertical scaling.
- Reduce Drive metric/status icons to 28 px, or 22 px on narrow cards.
- Show only the VIN value at 11 px, retaining its accessible label and native sensor details.
- Reduce plate text by 1 px and tighten the outline/padding while keeping the plate and VIN centred. The existing Plate country code editor setting supports GR, another code or an empty country section.

## 0.5.2 — Consistent device sparkline colours

- Use the main Energy graph's configured colour thresholds and full palette for device and Untracked sparklines, so the same wattage has the same colour in every graph.
- Retain automatic vertical scaling per device to keep small variations visible, independently of colour thresholds.
- Thin sparkline strokes to 1 px, retaining row height, missing-data gaps and the main graph's existing line width.

## 0.5.1 — Car image entities and refined vehicle details

- Add a visual-editor car-image entity selector. Use the entity picture or URL state and follow picture/token changes automatically, with clear unavailable status and no camera streaming.
- Match the approved Drive mockup with larger icons beside smaller labels, retaining full values, native details and narrow-card layouts.
- Style the smaller license plate with a neutral outline and country divider, with no coloured band or fill. Centre it with the VIN underneath; expose an optional country code, defaulting to GR.
- Preserve uploaded/static image alternatives and rebuild the synchronized HACS bundle.

## 0.5.0 — Device history, Alarmo controls and vehicle images

- Add compact device power sparklines, including Untracked, with automatic observed min/max scaling and green-to-red colours. Batch device history with the main graph and preserve gaps and unit conversion.
- Redesign Security with an Alarmo-style mode selector, a larger shield and prominent armed colours. Move compact sensor labels with native HA icons above the modes.
- Keep the PIN pad inside the card and visible while armed, including bypassed, triggered and entry/exit-delay states. Use inline arming review and code entry without action popups.
- Add an unchecked-by-default Alarmo bypass checkbox only when open sensors are present. Preserve required codes and exit delay, display confirmed bypass status, and clear transient codes/selections after use and lifecycle changes.
- Remove Security presence rows and their editor section; existing configuration is accepted but those rows are no longer displayed.
- Match Drive secure-state colours to Security. Add an optional image upload/local URL and compact license-plate text and VIN sensor rows between the title and image. Preserve exact VIN text and native sensor details.
- Rebuild the synchronized HACS bundle and keep asset-free release delivery.

## 0.4.0 — Compact mobile controls

- Compact Drive into two rows with icons for range/fuel/odometer and locks/doors/windows.
- Add state-based secure/alert/error/unknown colours and native sensor details on status tap/hold.
- Move parking into the header and preserve a plain maps link beside location age.

- Reorganize Energy into a left-focused current-power reading, stacked Day/Night/Total column and quieter estimated/forecast bill column.
- Show whole watts without rounding calculations or history; add faint dashed min/mid/max graph guides and aligned labels.
- Place Untracked alongside device readings; calculated Untracked is read-only rather than an action button.

- Add an optional Lights visual-editor toggle to group by location, packing compatible consecutive areas into three-light rows.
- Use 44 px light buttons, clear area headings/dividers, live counts and an Unassigned group without repeated location labels.
- Keep native details on hold, stable controls during state updates and visible unavailable statuses.

## 0.3.2 — HACS download compatibility

- Serve the tracked, verified collection bundle from raw tagged repository content to avoid oversized GitHub release-redirect headers in HACS 2.0.5.
- Publish releases without attached assets so HACS falls back to repository files; retain full ZIPs in CI artifacts.
- Verify that the tracked HACS bundle/notices exactly match a fresh build before publishing. No changes to card configuration or functionality.

## 0.3.1 — HACS support

- Add HACS custom Dashboard repository support with a single self-contained bundle containing all eleven cards and editors.
- Publish validated GitHub releases with the HACS asset, reproducible ZIP and dependency notices.
- Preserve manual installation and existing Ikio card configuration; document migration to HACS-managed resources.

## 0.3.0 — public repository migration

- Adopt the Ikio name across all eleven cards, shared packages, theme, editors, bundles and documentation.
- Import the full collection into ha-ikio-cards with fresh history, generic examples and no 3D card or household bindings.
- Keep the compact layouts, energy graph refinements, automatic lock states and editor typing fix from 0.2.3.
- Breaking namespace change: migrate saved card types to `custom:ikio-*-card` and use the Ikio resource URL.

## 0.2.3 — in development

- Fix interrupted typing in visual editors across all eleven cards, including Energy device names.
- Preserve focused fields when Home Assistant echoes configuration changes; continue applying external edits and list operations.

## 0.2.2 — in development

- Fix car lock indicators for HA binary lock sensors, including configurations saved with the previous locked/unlocked default.
- Automatically combine native locks and binary lock sensors; retain explicit inverted-binary mapping.
- Distinguish genuine unavailable/unknown/transitional/jammed states without changing door/window indicators.

## 0.2.1 — in development

- Make compact spacing the default throughout the collection: smaller padding, 4 px section gaps, 44 px reading targets and 24 px main values.
- Keep slider labels inline and combine related media, appliance, camera and location controls into rows without hiding readings.
- Use a plain Open location in maps link beside parking details.
- Reduce idle camera placeholder space and keep full native live-view sizing.
- Keep narrow-screen control rows usable rather than stacking every control.

## 0.2.0 — in development

- Replace light brightness bars and percentages with Home Assistant entity/device area labels; keep tap-to-toggle and native details on hold.
- Add optional location labels in the lights visual editor and refresh areas when registry metadata changes.
- Compact Home Energy header/totals while retaining 44 px interactive targets.
- Replace the energy graph footer with readable min/max vertical-axis labels from the displayed history window. Standalone Graph retains its footer.
- Version imported card resources so a new collection resource URL also refreshes its entry modules.

## 0.1.0 — in development

- Shared compact UI and native Home Assistant editor compatibility.
- Light Studio with mixed switches/lights, inline brightness, native details on hold.

- Implement the remaining ten cards: Graph, Energy, Comfort, Appliance, Media, Cleaning, Security, Camera, System and Drive.
- Add shared stable controls, native-style schema editors and optional matching HA dark/light theme.
- Add value-based graph gradients, billing-cycle totals, clickable circuit readings, Alarmo override confirmation and car status summaries.
