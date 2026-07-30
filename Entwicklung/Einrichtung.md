# Einrichtung

`mise` verwaltet die Runtime-Versionen; `task` führt Workflows aus und `uv`
verwaltet Python. Nach der Installation von mise:

```sh
mise install
task setup
```

Das Projekt verwendet npm und `frontend/package-lock.json`; pnpm wird nicht
verwendet. `task doctor` prüft Toolchain, virtuelle Umgebung und den von
Playwright verwendeten Browser.

Backend und Frontend starten gemeinsam mit `task dev`.
