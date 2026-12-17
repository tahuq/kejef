# kejef design notes

These design notes explain why kejef keeps its trailing summary report sorted, small and free of runtime dependencies.

Goal: trailing summary for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Windows accepts both slashes but some APIs only one, so this case is handled explicitly.
