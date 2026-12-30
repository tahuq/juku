# gewaz design notes

These design notes explain why gewaz keeps its speed score report sorted, small and free of runtime dependencies.

Covers speed score for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- US customary and imperial gallons differ by about 20 percent, so this case is handled explicitly.
