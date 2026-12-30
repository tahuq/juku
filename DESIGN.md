# vobeb design notes

These design notes explain why vobeb keeps its peer stats report sorted, small and free of runtime dependencies.

Covers peer stats for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Numeric pre-release identifiers compare numerically, others lexically, so this case is handled explicitly.
