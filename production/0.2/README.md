# Hardware Release 0.2

## Informazioni Generali

- **Versione**: 0.2
- **Stato**: ✅ Prodotta
- **Data produzione**: 2024-08-01
- **Tag Git**: `hw-0.2`

## Contenuto

| Cartella | Contenuto |
|----------|-----------|
| `gerber/` | File Gerber e drill per la produzione PCB (13 file) |
| `bom/` | BOM interattiva (ibom.html) |

## Sorgenti

I sorgenti KiCad di questa release sono nel tag Git `hw-0.2` nella cartella `hw/`.

```bash
git checkout hw-0.2
```

## Note di Produzione

- I file Gerber sono stati generati il 2024-08-01 da KiCad
- ProjectId nei file: `printer_heater_dev_rev02`
- Revisione schema/PCB: `0.2`

## Caratteristiche Questa Revisione

- 1 stadio alta potenza (riscaldatore) con IRLR7843
- 2 stadi bassa potenza (ventola + ausiliaria) con DMG3418L
- Connettore J12 4-vie per ventola + ausiliaria
- Connettore J11 2-vie per riscaldatore
- 3 mounting hole (H1-H3) collegati a GND
- Dimensioni: 75.40 × 56.05 mm

## Problemi Noti (risolti in 0.3)

- Enable ESP32 diretto da PWR_GOOD senza filtraggio RC
- HEATER_CTRL senza pull-up: rischio accensione indesiderata con ESP32 in reset
