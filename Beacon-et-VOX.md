# Beacon — identification et activation VOX

## Problème

Deux contraintes de la radio amateur FM sur relais :

1. **L'indicatif est obligatoire** (réglementation nationale et UIT) avant toute
   transmission de données numériques.
2. **Le VOX introduit un délai** : le commutateur VOX, puis le relais, prennent
   200–500 ms pour passer en émission. Sans précaution, le début de la
   transmission OFDM est tronqué et le préambule ZC est manqué.

## Solution : beacon de 612 ms

Chaque transmission commence par un bloc beacon inaudible (en bande de base)
qui résout les deux problèmes simultanément.

### Structure (8 kHz, avant suréchantillonnage × 6)

```
┌───────────────────────────────┬──────┬──────┬─────────────────────┬── data ──┐
│  Ton 1 kHz  ×  10 symboles    │ ZC#1 │ ZC#2 │  ANN × 5 symboles   │  frames  │
└───────────────────────────────┴──────┴──────┴─────────────────────┴──────────┘
  360 ms  (VOX + stabilisation)   72 ms          180 ms
```

| Bloc | Durée | Rôle |
|------|-------|------|
| Ton 1 kHz | 360 ms | Active le VOX ; donne au TX le temps de se stabiliser |
| ZC#1 + ZC#2 | 72 ms | Détecté par le `ZcCorrelator` du récepteur |
| ANN × 5 | 180 ms | BPSK : indicatif + mode + nom de fichier |
| **Total** | **612 ms** | |

### Pourquoi le ton 1 kHz ?

- **Le silence ne convient pas** aux utilisateurs VOX : aucun signal → le VOX
  ne bascule pas en émission → le ZC preamble est transmis sans porteuse.
- Le ton à 1 kHz (fréquence neutre, dans la bande FM) déclenche le VOX et
  maintient le TX actif sans déclencher le corrélateur ZC (aucune structure
  d'autocorrélation ZC).

---

## Format des 5 symboles ANN (360 bits MSB en premier)

```
bits   0-15  : magic   0xDA1D          (détection rapide)
bits  16-23  : N       longueur texte   (max 40 octets)
bits  24-343 : texte   UTF-8 "DE HB9TOB 64QAM-3/4 photo.jpg"  (zero-paddé à 40 B)
bits 344-359 : CRC-16/CCITT de (magic + len + texte)
```

5 symboles × 72 porteuses BPSK = 360 bits = 45 octets.
Le texte max est 40 octets, suffisant pour `"DE " + 12 (call) + 14 (mode) + 14 (fichier)`.

---

## Comportement du récepteur

```
ZcCorrelator détecte ZC#1+ZC#2 du beacon
  │
  ▼
decode_mode_header(ANN_0) → CRC fail (ANN n'est pas un mode header)
  │
  ▼
try_decode_beacon(ANN_0..4, channel_est)
  ├── magic 0xDA1D OK ?
  ├── CRC-16 OK ?
  └── Oui → affiche "Beacon: DE HB9TOB 64QAM-3/4 photo.jpg"
             search_start += 7 × SYMBOL_LEN  (saute sur le ZC de données)
             continue le scan
```

Le saut de `BEACON_SKIP_TO_DATA = 7` symboles positionne le scanner exactement
sur le ZC#1 de la première super-frame de données.

---

## Exemple de sortie RX

```
RustPIC RX
  WAV      : qso.wav (48 kHz, 45.2 s)
  Beacon   : DE HB9TOB 64QAM-3/4 photo.jpg
  Scanning : 18% (8.1 s)…

  Transmission #0
  Frame      Mode     SNRdB  BER%  LDPC_ok%  RS_ok/tot  RS_marg%  CRC
  -----------------------------------------------------------------------
      0  64QAM R3/4    28.4  0.12    99.8%    159/159     91.2%    OK
      1  64QAM R3/4    27.9  0.15    99.6%     47/47      88.7%    OK

  Saved    : photo.jpg (98 432 bytes)
```

---

## Configuration CLI

**TX** (`--callsign` obligatoire) :
```
tx --input photo.jpg --output photo.wav \
   --callsign HB9TOB --mod 64qam --rate 3/4
```

**RX** (pas de changement — l'indicatif est extrait automatiquement du beacon) :
```
rx --input qso.wav --outdir ./recu
```
