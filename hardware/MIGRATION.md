# Migration der KiCad-Dateien: Version 4 (KiCad 4.0.6) → KiCad 10

## Ausgangslage

Alle aktiven Projektdateien unter `hardware/spink0_adaption/` liegen im alten Format vor:

- `*.kicad_pcb` mit `(version 4) (host pcbnew 4.0.6)`
- `*.sch` im Legacy-Eeschema-Textformat (kein `.kicad_sch`)
- `*.pro` Legacy-Projektdateien (`version=1`)

KiCad 10 kann `version 4`-Dateien **nicht direkt öffnen**. Ein bloßes Umbenennen des
`version`-Headers funktioniert nicht (Parserfehler). Offizieller Weg: **erst KiCad 6, dann KiCad 10**.

## Voraussetzungen

- KiCad **6** (z. B. 6.0.x) und KiCad **10** installiert (können nebeneinander laufen)
- Migration auf dem Branch `vibe/tht-layout-d04331` durchführen (enthält bereits die
  THT-Umstellung, entfernten Jumper und die Ø3,2-mm-LED-Bohrungen — alles gültiges v4-Format,
  wandert verlustfrei mit)
- Vorher `git status` prüfen / sauberer Stand (Backups liegen zusätzlich in `archive/`)

## Schritt 1: Konvertierung mit KiCad 6

Für jedes der drei Projekte (`060_spink0_DB`, `060_spink0_MB`, `060_spink0_MB/merge`):

1. Projekt in **KiCad 6** öffnen (Projektdatei `pink0.pro` / `pink0_mergeMK1.pro`)
2. KiCad 6 konvertiert automatisch:
   - `pink0.sch` → `pink0.kicad_sch` (Legacy-Schematic wird übernommen)
   - `pink0.pro` → `pink0.kicad_pro`
   - `*.kicad_pcb` → v6-Format (`version 20211014`)
3. **Alles speichern** (Schematic + Board), alte Dateien werden dabei ersetzt bzw. die
   Legacy-Dateien können anschließend entfernt werden
4. Projekt schließen

## Schritt 2: Öffnen und Speichern in KiCad 10

1. Gleiches Projekt in **KiCad 10** öffnen
2. Board + Schematic speichern (Format `version 20260206` bzw. aktuelles v10-Format)
3. **DRC laufen lassen** (Board → Inspect → Design Rule Checker) und Meldungen prüfen

## Schritt 3: Footprint-Bibliotheken

Die Footprints sind in den v4-Boards vollständig **eingebettet** (Modul-Geometrie liegt in der
`.kicad_pcb`), die Boards öffnen sich daher ohne die alte `raffilibkicad`-Bibliothek. Die
vergebenen Footprint-Namen sind nur Referenzen. Für künftige Bearbeitungen/Footprint-Updates
auf die Standard-Bibliotheken mappen:

| bisheriger Name | Standard-Bibliothek (KiCad 6+) |
|---|---|
| `Resistors_ThroughHole:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | `Resistor_THT` |
| `Capacitors_ThroughHole:C_Disc_D5.0mm_W2.5mm_P5.0mm` / `CP_Radial_*` | `Capacitor_THT` |
| `LEDs:LED_D3.0mm` | `LED_THT` |
| `TO_SOT_Packages_THT:TO-92_Inline` | `Package_TO_SOT_THT` |
| `Housings_DIP:DIP-6_W7.62mm` / `DIP-14_W7.62mm` | `Package_DIP` |
| `Inductors_ThroughHole:L_Axial_*` | `Inductor_THT` |
| `Buttons_Switches_ThroughHole:SW_THT_6x6mm` | `Button_Switch_THT` |
| `Rotary_Encoder:RotaryEncoder_PEC11R_THT` | `Rotary_Encoder` |
| `Display_7Segment:7Segment_1Digit_DIP10_*` | `Display_7Segment` |
| `Pin_Headers:Pin_Header_Straight_1x03_Pitch2.54mm` | `Connector_PinHeader_2.54mm` |
| `raffilibkicad:jack_qingpu`, `PINHEAD_*`, `PI_ZERO` etc. | eigene Lib nötig (Footprints sind aber eingebettet) |

## Schritt 4: Nachkontrolle (wichtig wegen der THT-Umstellung)

- **DRC-Clearances:** die THT-Pads (Ø1,6–1,8 mm) sind größer als die alten SMD-Pads —
  Abstände zu benachbarten Leiterbahnen prüfen, ggf. nachrouten
- **Frontblende:** LED-Bohrungen sind jetzt Ø3,2 mm; das 7-Segment-Fenster (25,6 × 4,9 mm,
  Raster 7,5 mm) ist **noch auf SMD-Anzeigen bemessen** — THT-Anzeigen (10,2 mm breit)
  passen dort nicht hinein, Fenster muss ggf. vergrößert werden
- **Zonen:** falls welche angelegt werden, neu füllen (DRC erinnert daran)
- **3D-Modelle:** alte `${KISYS3DMOD}`-Pfade werden von KiCad 10 automatisch auf die neuen
  3D-Pfade umgebogen; fehlende Modelle sind kosmetisch
- **Netze:** die fest verdrahteten Jumper (J2/J3/J5/J7/J8, seismic-Variante) erscheinen als
  direkte Verbindungen — im v10-Board ggf. Netze bereinigen/vereinigen

## Referenzen

- KiCad-Doku „Legacy Formats (4.0 up to 6.0)": dev-docs.kicad.org/en/file-formats/legacy-4-to-6/
- Versionsschema: gleiche Major-Version = kompatibel; KiCad 6 öffnet v4/v5, KiCad 7+ nur KiCad 6+
