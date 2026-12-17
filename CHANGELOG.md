# Changelog — leispqosd

## [1.0.1] — 2026-12-17

### Changed
- Brand footer switched to the Matokipedo footer v1 used on every Ed site: dark bar, rounded logo, grey "Live infrastructure monitoring by" with **Matokipedo** in bold gold. Lite pages carry the same footer.

## [1.0.0] — 2026-12-04

### Added
- First release of the Lesotho ISP Tracker (site code `ls`), built from the current Namibia
  site (naispqosd 1.0.0) so it starts with every fix and feature of the other sites:
  shared Supabase backend with offline outbox, phone/email contact with E.164 conversion,
  automatic speed test, community translations, Lite pages, IODA national connectivity
  signal, independent-tracker header and footer.
- **Providers (4):** Vodacom Lesotho (1.7 million customers, FY2026), Econet Telecom
  Lesotho (mobile), Econet fixed/fibre, Starlink (licensed April 2025). Econet and
  Starlink publish no subscriber counts, so those stay blank, each with its source.
- **Languages:** English and Sesotho (the two official languages). Sesotho ships with
  the best-effort draft shared with the South Africa and Zimbabwe sites (same language,
  ISO 639-1 st), unreviewed; also on the Lite page (`lite-st.html`).
- 13 towns across all ten districts, matching the shared city_regions table.
- `+266` phone box (8-digit numbers). Provider suggestion from the number is off until
  operator ranges are verified.
