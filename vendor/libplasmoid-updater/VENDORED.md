Copy of libplasmoid-updater 0.1.5 (crates.io), GPL-3.0-or-later.

Changed: `chrono` replaced by `jiff` (RUSTSEC-2026-0543) and `quick-xml` raised to 0.41
(RUSTSEC-2026-0194, RUSTSEC-2026-0195), with the matching source edits. No upstream release
had done both when vendored (0.2.1 still required quick-xml 0.40). Drop this copy and the
`[patch.crates-io]` entry once one does.
