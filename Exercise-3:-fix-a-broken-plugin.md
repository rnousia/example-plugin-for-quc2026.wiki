TBA

Close VsCode for now

```bash
git remote add origin https://github.com/rnousia/example-plugin-for-quc2026.git
git fetch origin --tags
git reset --hard origin/main
uv sync

code painter-plugin.code-workspace

qpdt s

```