# kucip design notes

These design notes explain why kucip keeps its dtend report report sorted, small and free of runtime dependencies.

Goal: dtend report for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- UID collisions make clients merge unrelated events, so this case is handled explicitly.
