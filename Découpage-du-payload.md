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

| Modulation | bps | Bits/symbole OFDM |
|------------|-----|-------------------|
| BPSK       | 1   | 63                |
| QPSK       | 2   | 126               |
| 16-QAM     | 4   | 252               |

---

## Exemple complet : BPSK R1/2, payload = 191 octets

```
191 octets payload
  └─► 1 paquet RS
        └─► 255 octets RS codeword = 2040 bits
              └─► 17 blocs LDPC × 126 bits info → 17 × 252 = 4284 bits encodés
                    └─► ⌈4284/63⌉ = 68 symboles OFDM de données
```

Frame complète :

```
ZC#1 + ZC#2 + header + 68×data + EOT  =  72 symboles × 288 échantillons
                                        =  20 736 échantillons
                                        ≈  2.6 secondes @ 8 kHz
```

---

## Structure de la super-frame

```
┌──────┬──────┬────────┬─ data ──┬── re-sync ──┬─ data ──┬─────┐
│ ZC#1 │ ZC#2 │ header │ D×12   │ ZC (resync) │ D×…    │ EOT │
└──────┴──────┴────────┴─────────┴─────────────┴─────────┴─────┘
```

Le re-sync ZC est optionnel (activé via `has_resync`), inséré toutes les 12 trames de données pour les transmissions longues.

L'EOT transporte le **CRC-32/IEEE-802.3** du payload original sur les 32 premières sous-porteuses en BPSK.
