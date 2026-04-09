# Découpage du payload pour la transmission

La chaîne complète, couche par couche.

---

## 1. Découpage en paquets RS — 191 octets/paquet

```
payload (N octets)
  ├── paquet 0 : bytes [0..191]
  ├── paquet 1 : bytes [191..382]
  └── paquet P : bytes [P×191 .. fin]  ← zéro-paddé à 191 si trop court
```

`packet_count = ⌈N / 191⌉` — ce nombre est transmis dans le mode header.

---

## 2. Encodage RS par paquet — 191 → 255 octets

Chaque paquet de 191 octets est encodé en un **codeword RS(255,191)** :

```
[ parity₀…parity₆₃ | info₀…info₁₉₀ ]   (255 octets = 2040 bits)
         64 octets          191 octets
```

Budget de correction : `2·erreurs + effacements ≤ 64`.

---

## 3. Découpage en blocs LDPC — k bits/bloc

Le codeword RS de 2040 bits est aplati MSB-first et découpé en **⌈2040/k⌉ blocs LDPC** :

| Rate LDPC | k (bits info) | Blocs par RS |
|-----------|---------------|--------------|
| 1/2       | 126           | 17           |
| 2/3       | 168           | 13           |
| 3/4       | 189           | 11           |
| 5/6       | 210           | 10           |

Chaque bloc de k bits est encodé → **252 bits** (n fixe pour tous les taux).

Les blocs LDPC qui n'ont pas convergé au décodage sont transmis au RS comme **effacements**, ce qui maximise l'utilisation du budget de correction.

---

## 4. Modulation OFDM — 63 sous-porteuses de données

Les bits LDPC encodés sont découpés en tranches de `63 × bps` bits, chacune formant un symbole OFDM :

| Modulation | bps | Bits/symbole OFDM | SNR min typique |
|------------|-----|-------------------|-----------------|
| BPSK       | 1   | 63                | ~4 dB           |
| QPSK       | 2   | 126               | ~7 dB           |
| 16-QAM     | 4   | 252               | ~12 dB          |
| 32-QAM     | 5   | 315               | ~15 dB          |
| 64-QAM     | 6   | 378               | ~21 dB          |

---

## 5. Multi-super-frames pour les grands payloads

Le nombre maximal de symboles OFDM par super-frame est limité à **1400** (constante `MAX_DATA_SYMS_PER_FRAME`) pour contenir la dérive d'horloge. Au-delà, le payload est découpé en plusieurs super-frames successives.

Le mode header encode un champ `packet_offset` (13 bits) indiquant le numéro du premier paquet RS de cette super-frame. Le récepteur réassemble les super-frames dans l'ordre.

Nombre de paquets par super-frame selon le mode :

| Modulation | Rate | Paquets/super-frame | Payload max/super-frame |
|------------|------|---------------------|-------------------------|
| BPSK       | 1/2  | 31                  | ~6 KB                   |
| QPSK       | 3/4  | 125                 | ~24 KB                  |
| 16-QAM     | 3/4  | 250                 | ~48 KB                  |
| 64-QAM     | 3/4  | 175                 | ~33 KB                  |

---

## Exemple complet : 64-QAM R3/4, payload = 100 000 octets

```
100 000 octets payload
  └─► 524 paquets RS (dernière paddé à 191)
        └─► 524 × 11 = 5764 blocs LDPC × 189 bits info → 5764 × 252 = 1 452 528 bits encodés
              └─► 1 452 528 / 378 = 3842 symboles OFDM de données
                    └─► 3 super-frames : 175 + 175 + 174 paquets
```

Chaque super-frame :

```
ZC#1 + ZC#2 + header + données + ZC_resync×N + EOT
```

La durée totale pour 100 KB en 64-QAM R3/4 @ 8 kHz :
`(3 × (3 + 1276 + 107 + 1)) × 288 ≈ 3.9 s`

---

## Structure de la super-frame

```
┌──────┬──────┬────────┬─ data ──┬── re-sync ──┬─ data ──┬─────┐
│ ZC#1 │ ZC#2 │ header │ D×12   │ ZC (resync) │ D×…    │ EOT │
└──────┴──────┴────────┴─────────┴─────────────┴─────────┴─────┘
```

Le re-sync ZC est optionnel (activé via `has_resync`), inséré toutes les 12 trames de données pour les transmissions longues.

L'EOT transporte le **CRC-32/IEEE-802.3** du payload original sur les 32 premières sous-porteuses en BPSK.

Voir [[Resync-et-correction-de-derive]] pour le mécanisme de synchronisation continue.
