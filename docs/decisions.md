# Decisioni Progettuali

Documentazione delle decisioni prese per la struttura del repository e la gestione del progetto.

---

## 1. Denominazione Revisioni: Semantic Versioning

**Decisione**: Usare semver (`0.2`, `1.0`, `1.1`, `2.0`) invece di lettere (`A`, `B`, `C`) o numeri sequenziali (`rev01`, `rev02`).

**Motivazione**:
- La scheda fisica prodotta riporta **"0.2"** sulla serigrafia — mantenuto per coerenza
- Semver comunica meglio l'impatto delle modifiche: `1.0` = prima stabile, `1.1` = correzione minore, `2.0` = ridisegno
- Evita la confusione della precedente numerazione (`rev01`, `rev02`, `rev03` non dicevano nulla sulla stabilità)

**Conseguenze**:
- Tag Git: `hw-0.2`, `hw-1.0`, etc.
- Branch: `dev-0.3`, `dev-1.1`, etc.
- Cartelle produzione: `production/0.2/`, `production/1.0/`, etc.

---

## 2. Struttura: `production/` separata da `hw/`

**Decisione**: Tenere i file di produzione (Gerber, BOM) in una cartella `production/` al livello root, **fuori** da `hw/`.

**Motivazione**:
- KiCad scansiona la cartella del progetto (`hw/`) — avere `releases/` al suo interno creava "rumore" nell'interfaccia
- Separazione netta tra **sorgenti** (modificabili) e **snapshot di produzione** (immutabili)
- più facile da capire: `hw/` = dove lavori, `production/` = cosa hai prodotto

**Struttura prima/dopo**:
```
Prima (sconsigliata):          Dopo (attuale):
hw/                            hw/
├── *.kicad_*                  ├── *.kicad_*
└── releases/                  └── (solo sorgenti)
    └── 0.2/
        ├── gerber/
        └── bom/
                           production/
                           └── 0.2/
                               ├── gerber/
                               └── bom/
```

---

## 3. Trunk Unico in `hw/`

**Decisione**: Un solo "trunk" attivo in `hw/`, non una cartella per ogni revisione.

**Motivazione**:
- Non serve lavorare in parallelo su più revisioni
- La storia è preservata dai **tag Git** (es. `hw-0.2`; `hw-1.0` verrà creato al rilascio)
- I file di produzione sono in `production/`, non serve tenere i sorgenti duplicati
- più semplice da gestire: apri `hw/printer_heater.kicad_pro` e sei sempre sul lavoro corrente

**Come tornare a una versione vecchia**:
```bash
git checkout hw-0.2    # sorgenti esatti della 0.2
```

---

## 4. Revisione 0.3 senza Tag (finché non rilasciata)

**Decisione**: La 0.3 in sviluppo **non ha tag** né cartella in `production/`. Diventerà `1.0` al rilascio.

**Motivazione**:
- La 0.3 è **incompleta** (routing mancante, Gerber non rigenerati)
- Taggare una versione non producibile sarebbe fuorviante
- Semver: si passa direttamente a `1.0` quando pronta, saltando lo "0.3" come release pubblica

**Flusso**:
```
dev-0.3 (branch) ──completamento──▶ master ──tag──▶ hw-1.0
       │                              │              │
       │                              │              └── production/1.0/
       └── lavoro in corso            └── merge
```

---

## 5. File KiCad Rinominati

**Decisione**: Rinominare `printer_heater_dev_rev02.*` → `printer_heater.*` aggiornando i riferimenti interni con ricerca e sostituzione.

**Motivazione**:
- Nomi puliti e consistenti nel repository
- Il prefisso "dev_revXX" non ha più senso con la nuova convenzione semver

**Attenzione**: I file `.kicad_sch` contengono riferimenti `(project "nome_progetto")` nelle istanze. Rinominare solo i file senza aggiornare questi riferimenti romperebbe il progetto. La ricerca e sostituzione dei riferimenti è **obbligatoria**.

---

## 6. File Esclusi dal Repository

**Decisione**: Escludere tramite `.gitignore`:

| File | Motivo |
|------|--------|
| `*-backups/` | Backup automatici KiCad, ridondanti con Git |
| `fp-info-cache` | Cache rigenerata automaticamente da KiCad |
| `replicate_layout.log` | Log del plugin, rigenerato ad ogni uso |
| `*.lck`, `~*` | Lock file temporanei |
| `.kicad_prl` | Impostazioni locali (posizione finestre, etc.) — opzionale |

**File INCLUSI** (importanti):
- `fp-lib-table` — riferimento alle librerie footprint custom
- `ibom.config.ini` — configurazione per rigenerare la BOM interattiva
- `CustomFootprints.pretty/` — footprint personalizzati
- `3DModels/` — modelli STEP per viewer 3D

---

## 7. Storia Pre-0.2 Non Inclusa

**Decisione**: Non includere nel repository le versioni precedenti alla 0.2.

**Motivazione**:
- Le versioni precedenti erano affette da problemi di gioventù (3 stadi ad alta potenza sovradimensionati)
- La 0.2 rappresenta la prima architettura "giusta" (1 HP + 2 LP)
- Chi ha bisogno degli schemi originali li ha già in locale

**Conseguenza**: La documentazione parte dalla 0.2 come baseline.
