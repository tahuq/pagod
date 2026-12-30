# nusob design notes

These design notes explain why nusob keeps its decimal sort report sorted, small and free of runtime dependencies.

Goal: decimal sort for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
