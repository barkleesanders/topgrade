Copy of system_shutdown 4.1.0 (crates.io), MIT/Apache-2.0.

Changed: `zbus` raised from 5 to 6.9.0 (RUSTSEC-2026-0724; also drops the unmaintained
zvariant/zbus_names crates, RUSTSEC-2026-0370..0372), with the matching source edits. Upstream
had no zbus 6 release when vendored. Drop this copy and the `[patch.crates-io]` entry once it does.
