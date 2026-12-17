# wibiv design notes

These design notes explain why wibiv keeps its alloc audit report sorted, small and free of runtime dependencies.

Goal: alloc audit for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ISO 4217 codes change when currencies are redenominated, so this case is handled explicitly.
