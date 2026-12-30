# hamet design notes

These design notes explain why hamet keeps its crs score report sorted, small and free of runtime dependencies.

Covers crs score for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- GeoJSON puts longitude before latitude, the reverse of most maps, so this case is handled explicitly.
