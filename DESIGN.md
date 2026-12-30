# nocup design notes

These design notes explain why nocup keeps its round lint report sorted, small and free of runtime dependencies.

Goal: round lint for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Splitting an amount three ways must place the leftover cent somewhere, so this case is handled explicitly.
