# Storia Hardware

Documentazione tecnica delle revisioni hardware del Printer Heater.

---

## Panoramica Revisioni

```
0.2 (PRODOTTA) ─────────────────────────────────────▶ 0.3 (in sviluppo)
   │                                                    │
   │ tag: hw-0.2                                        │ branch: dev-0.3
   │ production/0.2/                                    │ diventerà 1.0
   ▼                                                    ▼
 Stabile                                           Correzioni in corso
```

| Versione | Stato | Tag/Branch | Descrizione |
|----------|-------|------------|-------------|
| **0.2** | ✅ Prodotta | `hw-0.2` | Prima revisione prodotta (2024-08-01) |
| **0.3** | 🔨 In sviluppo | `dev-0.3` | Correzione abilitazione ESP32 + safe-state riscaldatore |
| **1.0** | 🔜 Pianificata | — | Rilascio della 0.3 completata |

---

## Revisione 0.2 — Baseline Prodotta

**Data produzione**: 2024-08-01
**Tag Git**: `hw-0.2`
**File produzione**: `production/0.2/`

### Caratteristiche

| Aspetto | Dettaglio |
|---------|-----------|
| Dimensioni PCB | 75.40 × 56.05 mm (angoli arrotondati R2mm) |
| Microcontrollore | ESP32-S3 |
| Alimentatore | MP2338 (step-down) |
| Stadi di potenza | 1× alta potenza + 2× bassa potenza |
| Mounting hole | 3× (H1-H3) collegati a GND |

### Stadi di Uscita

| Stadio | Componente | Connettore | Uso |
|--------|------------|------------|-----|
| Alta potenza | IRLR7843 (MOSFET) + PMBT3904 | J11 (2-vie) | Riscaldatore |
| Bassa potenza 1 | DMG3418L (MOSFET) | J12 (4-vie) | Ventola |
| Bassa potenza 2 | DMG3418L (MOSFET) | J12 (4-vie) | Uscita ausiliaria |

### Pinout Connettori

**J11 — Riscaldatore (2-vie)**
| Pin | Segnale |
|-----|---------|
| 1 | Heater output (low-side) |
| 2 | Vin |

**J12 — Ventola + Aux (4-vie)**
| Pin | Segnale |
|-----|---------|
| 1 | PWR1_OUT (ausiliaria, drain Q5) |
| 2 | Vin |
| 3 | FAN_OUT (ventola, drain Q4) |
| 4 | Vin |

### Distinta Base (BOM)

- **63 componenti** in BOM (esclusi test point e mounting hole)
- **79 footprint** totali su PCB (inclusi 2 loghi)
- Componenti critici:
  - 1× IRLR7843 (MOSFET alta potenza)
  - 2× DMG3418L (MOSFET bassa potenza)
  - 2× PMBT3904 (driver)
  - 1× MP2338 (alimentatore)
  - 1× ESP32-S3 (controllo)

### Problemi Noti (risolti in 0.3)

1. **Enable ESP32 diretto**: `PWR_GOOD` collegato direttamente a `ESP_EN` tramite JP2, senza filtraggio RC. Possibili problemi di affidabilità di avvio.
2. **HEATER_CTRL senza pull-up**: con ESP32 in reset o GPIO ad alta impedenza, il riscaldatore potrebbe accendersi indesideratamente.

---

## Revisione 0.3 — Correzioni in Sviluppo

**Branch Git**: `dev-0.3`
**Stato**: 🔨 Lavoro in corso — **NON producibile**
**Destinazione**: diventerà **1.0** al rilascio

### Modifiche Schematiche

#### 1. Enable/Reset ESP32 — Filtraggio RC
**File**: `controllo.kicad_sch`

| Componente | Valore | Package | Funzione |
|------------|--------|---------|----------|
| R9 (nuovo) | 10 kΩ | 0805 | Resistenza serie su enable |
| C6 (nuovo) | 1 µF | 0805 | Condensatore di filtro (in parallelo a C4 100nF) |

```
Prima (0.2):              Dopo (0.3):
PWR_GOOD ─JP2─ ESP_EN     PWR_GOOD ─JP2─ R9 10k ─ ESP_EN
              │                          │
             C4 100nF                   C4 100nF + C6 1µF
              │                          │
             GND                        GND
```

**Scopo**: Ritardo/filtraggio RC sull'enable dell'ESP32 dopo il PWR_GOOD, migliorando l'affidabilità di avvio.

#### 2. Safe-State Riscaldatore — Pull-up
**File**: `potenza.kicad_sch`

| Componente | Valore | Package | Funzione |
|------------|--------|---------|----------|
| R12 (nuovo) | 10 kΩ | 0805 | Pull-up HEATER_CTRL → +3V3 |

```
                     +3V3
                       │
                     R12 10k (NUOVO)
                       │
ESP32 ─────────── HEATER_CTRL ─ R13 220 ─ Q1
```

**Scopo**: Il comando è attivo basso. Con ESP32 in reset o GPIO ad alta impedenza, il pull-up mantiene HEATER_CTRL alto → riscaldatore **spento**. Evita accensioni indesiderate.

### Impatto BOM

| Metrica | 0.2 | 0.3 | Delta |
|---------|-----|-----|-------|
| Footprint totali | 79 | 82 | +3 |
| Resistenze 10 kΩ 0805 | 6 | 8 | +2 (R9, R12) |
| Condensatori 1 µF 0805 | 0 | 1 | +1 (C6) |
| Componenti rimossi | — | 0 | — |

### Stato PCB — ⚠️ INCOMPLETO

| Aspetto | Stato |
|---------|-------|
| Nuovi footprint | ✅ Posizionati (R9, C6, R12) |
| Routing | ❌ **NON completato** — nuovi pad isolati |
| Segmenti pista | 439 (identici alla 0.2) |
| Via | 188 (identici alla 0.2) |
| Zone rame | 12 (identiche alla 0.2) |

**Dettaglio**: I 3 nuovi componenti sono presenti sul PCB ma **non cablati**. Le net `Net-(JP2-A)`, `ESP_EN` (lato R9/C6) e `HEATER_CTRL` (lato R12) non hanno piste associate.

### File di Produzione — ⚠️ NON AGGIORNATI

- I file in `production/0.2/` sono **gli unici** disponibili
- **NON esistono** Gerber/BOM per la 0.3
- Quelli nella cartella sorgente originale erano copie della 0.2 (non rigenerati)

### Cosa Fare Prima del Rilascio 1.0

- [ ] Completare routing di R9, C6, R12 su PCB
- [ ] Verificare DRC pulito
- [ ] Risolvere warning ERC (GND vs power flag)
- [ ] Rigenerare file Gerber + drill
- [ ] Rigenerare BOM interattiva
- [ ] Creare `production/1.0/` con i nuovi file
- [ ] Tag `hw-1.0`

---

## Confronto Rapido 0.2 → 0.3

| Aspetto | 0.2 | 0.3 |
|---------|-----|-----|
| Enable ESP32 | Diretto | RC filtrato (R9+C6) |
| Safe-state riscaldatore | ❌ Assente | ✅ Pull-up R12 |
| Componenti BOM | 63 | 66 (+3) |
| Routing PCB | ✅ Completo | ❌ Incompleto |
| Gerber disponibili | ✅ Sì | ❌ No |
| Producibile | ✅ Sì | ❌ No |
