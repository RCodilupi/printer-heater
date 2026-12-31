# Printer Heater

Hardware e software per il riscaldatore della stampante 3D.

## Struttura Repository

```
printer-heater/
├── hw/                    # Hardware KiCad (trunk attivo)
│   ├── printer_heater.kicad_pro
│   ├── printer_heater.kicad_sch
│   ├── printer_heater.kicad_pcb
│   ├── CustomFootprints.pretty/
│   └── 3DModels/
├── production/            # File di produzione per release
│   └── 0.2/               # Prima versione prodotta
│       ├── gerber/
│       ├── bom/
│       └── README.md
├── sw/                    # Software
│   └── esphome/           # Configurazioni ESPHome
└── docs/                  # Documentazione
```

## Revisioni Hardware

| Versione | Stato | Tag Git | Branch | Note |
|----------|-------|---------|--------|------|
| 0.2 | ✅ Prodotta | `hw-0.2` | `master` | Prima revisione prodotta |
| 0.3 | 🔨 In sviluppo | — | `dev-0.3` | Fix enable ESP32 + safe-state riscaldatore |
| 1.0 | 🔜 Pianificata | — | — | Prima release stabile (ex 0.3) |

## Come usare

### Aprire il progetto hardware
Apri `hw/printer_heater.kicad_pro` con KiCad 8.0+

### Tornare a una revisione specifica
```bash
# Vista della release 0.2 (sorgenti + file produzione)
git checkout hw-0.2

# Tornare allo sviluppo attuale
git checkout dev-0.3      # sviluppo 0.3 in corso
git checkout master       # ultima release stabile
```

### File di produzione
I file Gerber e BOM per ogni release sono in `production/<versione>/`.
Non è necessario rigenerarli.

## Convenzioni

- **Naming revisioni**: Semantic Versioning (`0.2`, `1.0`, `1.1`, `2.0`)
- **Tag Git**: `hw-<versione>` (es: `hw-0.2`, `hw-1.0`)
- **Branch sviluppo**: `dev-<versione>` (es: `dev-0.3`)
- **File produzione**: `production/<versione>/` (gerber, BOM, note)
