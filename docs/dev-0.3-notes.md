# Note di Sviluppo — Revisione 0.3

> **Branch**: `dev-0.3`
> **Stato**: 🔨 Lavoro in corso — **NON producibile**
> **Destinazione**: diventerà **1.0** al rilascio

Questo file contiene note specifiche dello sviluppo in corso.
La storia tecnica completa è in [hardware-history.md](hardware-history.md).

---

## Modifiche Rispetto alla 0.2

### Schema

| Dove | Cosa | Componente |
|------|------|------------|
| `controllo.kicad_sch` | Filtraggio RC enable ESP32 | R9 (10k) + C6 (1µF) |
| `potenza.kicad_sch` | Pull-up di safe-state del riscaldatore | R12 (10k) |

Dettagli in [hardware-history.md](hardware-history.md#revisione-03--correzioni-in-sviluppo).

### PCB

- 3 nuovi footprint posizionati: **R9, C6, R12**
- Dimensioni scheda invariate: 75.40 × 56.05 mm

---

## Stato Lavori

### Completato
- [x] Modifiche schematiche (R9, C6, R12)
- [x] Posizionamento footprint su PCB

### In Corso / Da Fare
- [ ] **Routing PCB**: i 3 nuovi componenti sono posizionati ma **non cablati**
  - Net `Net-(JP2-A)` senza piste
  - Pad `ESP_EN` (R9/C6) isolati
  - Pad `HEATER_CTRL` (R12) isolato
- [ ] **ERC**: risolvere warning GND vs power flag
- [ ] **Simboli custom**: verificare compatibilità KiCad 8 (creati con KiCad 9)
- [ ] **DRC**: verifica finale prima del rilascio

---

## Checklist Rilascio 1.0

Quando tutto è completo:

1. [ ] Routing completato e DRC pulito
2. [ ] ERC senza errori bloccanti
3. [ ] Rigenerare file **Gerber + drill** da KiCad
4. [ ] Rigenerare **BOM interattiva** (ibom)
5. [ ] Creare `production/1.0/` con:
   ```
   production/1.0/
   ├── gerber/
   ├── bom/
   └── README.md    # data, fornitore, note
   ```
6. [ ] Merge `dev-0.3` → `master`
7. [ ] Tag: `git tag -a hw-1.0 -m "Revisione hardware 1.0"`
8. [ ] Push: `git push origin master --tags`

---

## Note Tecniche

### Rinumerazione Componenti

Rispetto alla 0.2, alcuni designatori sono cambiati per fare spazio ai nuovi componenti:
- Vecchio `R11` (220Ω) → ora `R13`
- Vecchio `C6` (22µF) → ora `C7`
- Nuovi: `R9`, `R12`, `C6`

### File da NON Copiare nella Produzione 1.0

I Gerber/BOM eventualmente presenti nella cartella di lavoro locale della 0.3
**non sono validi** — sono copie della 0.2. Rigenerarli sempre da zero.
