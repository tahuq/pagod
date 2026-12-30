# zapic design notes

These design notes explain why zapic keeps its entry diff report sorted, small and free of runtime dependencies.

Goal: entry diff for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Entries with ../ in the name can write outside the target directory (zip slip), so this case is handled explicitly.
