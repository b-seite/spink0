# Archiv

Veraltete und überflüssige Dateien, verschoben aus dem aktiven Arbeitsbaum
(Commit "move old/superseded files to archive/"). Die ursprüngliche Pfadstruktur
ist erhalten.

Inhalt:
- `hardware/pink-0.*`, `hardware/BOM.txt` — ursprüngliches EAGLE-Design (pink-0, 2017), ersetzt durch `hardware/spink0_adaption/` (KiCad)
- `hardware/spink0_adaption/**` — automatische Backup-Dateien (`*.bak`, `*-bak`), alte Exporte (`*.net`, `pink0.xml`, `pink0` CSV), alte Plots (`*.pdf`, `*.jpg`), `pink0_BOM_old.csv`, doppelte BOM-Dokumente (`pink0_MB_and_DB_BOM.*`), Gerber/Drill der alten Merge-Version (`merge/gerber/`)
- `support/modeswitch/` — ehemals `support/modeswitch/old/*.sh`

Aktiv bleiben: die KiCad-Projekte unter `hardware/spink0_adaption/` (`.kicad_pcb`, `.sch`, `.pro`) und die aktuellen BOM-CSVs.
