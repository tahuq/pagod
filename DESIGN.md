# tuseg design notes

These design notes explain why tuseg keeps its cents count report sorted, small and free of runtime dependencies.

Goal: cents count for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Currencies have different minor units: JPY has none, KWD has three, so this case is handled explicitly.
