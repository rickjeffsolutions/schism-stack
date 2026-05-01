# CHANGELOG

All notable changes to SchismStack will be documented in this file.

---

## [2.4.1] - 2026-04-18

- Hotfix for giving record portability failing silently when donor history exceeded 10 years (#1337) — this was causing partial imports that looked complete but weren't, which is a bad time
- Fixed asset inventory dispute UI not rendering faction labels correctly after the refactor in 2.4.0
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Overhauled the membership migration engine to handle mid-split transfers where members have pledges outstanding in both factions (#892) — took longer than expected but it's solid now
- Added support for multi-faction communication channels with configurable theological-neutrality filters so neither side feels like the software is picking a winner
- Improved bulk export of giving records to be compatible with more downstream accounting formats (finally fixed the edge case with legacy per-envelope donors)
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Patched a regression where asset dispute workflows would deadlock if both factions submitted competing claims within the same 60-second window (#441) — found this via a real user report, fun bug to track down
- Parish-scale schisms (500+ affected households) now load the reconciliation dashboard without timing out; apparently nobody tested that path at scale until recently
- Minor fixes

---

## [2.2.0] - 2025-08-29

- Initial support for full denominational schism mode — this is the big one, handles coordinated splits across multiple parishes with shared asset pools and centralized giving record arbitration
- Membership migration now preserves small group affiliations and volunteer role history during transfer, not just the top-level roster data (#788)
- Rewrote the onboarding flow for new factions because the old one assumed you knew what you were doing, which is a bad assumption during an active schism