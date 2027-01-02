# AGENTS.md

Istruzioni per agenti e contributi al progetto **Printer Heater**.

---

## Panoramica

Progetto hardware/software per un riscaldatore controllato via ESP32 per stampanti 3D.

- **Hardware**: KiCad 8.0+ (progetto in `hw/`)
- **Software**: ESPHome (configurazioni in `sw/esphome/` — da popolare)
- **Ultima release prodotta**: 0.2 (tag `hw-0.2`)
- **Sviluppo attivo**: 0.3 su branch `dev-0.3` (diventerà 1.0 al rilascio)

---

## Struttura Repository

```
printer-heater/
├── hw/                    # Sorgenti KiCad (TRUNK ATTIVO)
│   ├── printer_heater.kicad_pro
│   ├── printer_heater.kicad_sch   # Schema principale
│   ├── printer_heater.kicad_pcb   # PCB layout
│   ├── alimentazione.kicad_sch    # Stadio alimentazione (MP2338)
│   ├── controllo.kicad_sch        # Controllo ESP32-S3
│   ├── potenza.kicad_sch          # Stadio alta potenza (riscaldatore)
│   ├── bassa_potenza.kicad_sch    # Stadi bassa potenza (ventola/aux)
│   ├── connectors.kicad_sch       # Connettori e mounting hole
│   ├── CustomFootprints.pretty/   # Footprint personalizzati
│   ├── 3DModels/                  # Modelli STEP per viewer 3D
│   ├── fp-lib-table               # Tabella librerie footprint
│   └── ibom.config.ini            # Config generazione BOM interattiva
├── production/            # File di produzione (NON modificare!)
│   └── 0.2/
│       ├── gerber/                # 13 file Gerber/drill
│       ├── bom/ibom.html          # BOM interattiva
│       └── README.md              # Note release
├── sw/
│   └── esphome/           # Configurazioni ESPHome (da popolare)
├── docs/                  # Documentazione progetto
├── AGENTS.md              # Questo file
└── README.md              # Panoramica repo
```

---

## Convenzioni

### Denominazione revisioni
- **Semantic Versioning**: `0.2`, `1.0`, `1.1`, `2.0`
- La `0.2` è coerente con la serigrafia sulla scheda fisica prodotta
- La prossima release sarà `1.0` (attuale 0.3 in sviluppo)

### Git
| Cosa | Convenzione | Esempio |
|------|------------|---------|
| Tag release | `hw-<versione>` | `hw-0.2`, `hw-1.0` |
| Branch sviluppo | `dev-<versione>` | `dev-0.3`, `dev-1.1` |
| Branch stabile | `master` | Ultima release prodotta |

### File KiCad
- Tutti i file principali usano il prefisso `printer_heater.*`
- Gli schemi secondari hanno nomi descrittivi (`alimentazione`, `controllo`, etc.)
- **NON rinominare** i file senza aggiornare i riferimenti interni (istanze `project "..."`)

---

## Flusso di Lavoro

### Sviluppo di una nuova revisione

1. Crea un branch: `git checkout -b dev-<versione>`
2. Lavora sui file in `hw/`
3. Commit regolari con messaggi descrittivi
4. Quando pronto per il rilascio, vedi sotto

### Rilascio di una nuova versione

1. **Completa il progetto**: routing finito, ERC/DRC puliti
2. **Genera i file di produzione** da KiCad:
   - Gerber + drill
   - BOM interattiva (ibom)
3. **Crea la cartella** `production/<versione>/`:
   ```
   production/1.0/
   ├── gerber/
   ├── bom/
   └── README.md    # Data, fornitore, note
   ```
4. **Commit** su `master` (dopo merge del branch di sviluppo)
5. **Tagga**: `git tag -a hw-1.0 -m "Descrizione release"`
6. **Push**: `git push origin master --tags`

### Tornare a una release precedente

```bash
# Vedi i sorgenti esatti della 0.2
git checkout hw-0.2

# Torna allo sviluppo
git checkout dev-0.3
```

---

## Regole

### DA FARE
- ✅ Lavorare sul branch `dev-<versione>` per lo sviluppo
- ✅ Tenere `hw/` come unico trunk attivo
- ✅ Documentare le modifiche nei messaggi di commit
- ✅ Aggiornare `docs/hardware-history.md` con ogni cambiamento significativo

### DA NON FARE
- ❌ **NON modificare** i file in `production/` — sono snapshot storici
- ❌ **NON committare** file di cache KiCad (`fp-info-cache`, `*.log`, `*-backups/`)
- ❌ **NON committare** file `.lck` o `~*` (lock files)
- ❌ **NON rinominare** i file KiCad senza aggiornare i riferimenti interni (ricerca e sostituzione)
- ❌ **NON lavorare** su più revisioni in parallelo — un trunk alla volta

---

## Problemi Noti

### Rev 0.3 (in sviluppo)
- [ ] **Routing incompleto**: R9, C6, R12 posizionati ma non cablati su PCB
- [ ] **Gerber/BOM non rigenerati**: in `production/` ci sono solo quelli della 0.2
- [ ] **ERC warnings**: conflitto GND vs power flag (presente anche nella 0.2)
- [ ] **Simboli custom**: creati con KiCad 9, warning su KiCad 8

### Da risolvere prima della 1.0
1. Completare routing dei nuovi componenti
2. Rigenerare Gerber e BOM
3. Risolvere warning ERC
4. Verificare compatibilità simboli con KiCad 8

---

## Risorse

- **Repository**: https://github.com/RCodilupi/printer-heater
- **Documentazione storia**: [docs/hardware-history.md](docs/hardware-history.md)
- **Decisioni progettuali**: [docs/decisions.md](docs/decisions.md)
- **KiCad**: versione 8.0+ richiesta
