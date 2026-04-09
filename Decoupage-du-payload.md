# Découpage du payload pour la transmission

La chaîne complète, couche par couche.

---

## 1. Découpage en paquets RS

Le payload est découpé en paquets de `rs_k` octets, selon le niveau RS choisi :

| Niveau | RS params   | rs_k (octets/paquet) | Parité (2t) |
|--------|-------------|----------------------|-------------|
| L0     | RS(255,239) | 239                  | 16 octets   |
| L1     | RS(255,191) | 191 (**défaut**)     | 64 octets   |
| L2     | RS(255,127) | 127                  | 128 octets  |

```
payload (N octets)
  ├── paquet 0 : bytes [0..rs_k]
  ├── paquet 1 : bytes [rs_k..2×rs_k]
  └── paquet P : bytes [P×rs_k .. fin]  ← zéro-paddé si trop court
```

`packet_count = ⌈N / rs_k⌉` — transmis dans le mode header (12 bits, max 4095 paquets).

---

## 2. Encodage RS par paquet — M-entrelacement

Chaque paquet est encodé en un **codeword RS(255, rs_k)** de 255 octets.

Les codewords sont traités par **groupes de M** (entrelacement M-voies par octets) :

```
flat[b] = codeword[b % M][b / M]   pour b ∈ [0 .. M×255)
```

Un bloc LDPC défaillant touche `⌈k/8⌉` octets consécutifs dans le flux plat, soit au plus
`⌈k/(8·M)⌉` octets **dans chaque** codeword RS — ce qui reste inférieur à 2t.

M est calculé automatiquement :

```
M = ⌈ ⌈k/8⌉ / rs_2t ⌉
```

### Valeurs de M selon le taux LDPC et le niveau RS (z=210)

| Rate | k    | L0 (2t=16) | L1 (2t=64) | L2 (2t=128) |
|------|------|-----------|-----------|------------|
| 1/2  | 1260 | M=10      | M=3       | M=2        |
| 2/3  | 1680 | M=14      | M=4       | M=2        |
| 3/4  | 1890 | M=15      | M=4       | M=3        |
| 5/6  | 2100 | M=17      | M=5       | M=3        |

---

## 3. Encodage LDPC — k bits/bloc, n=2520

Le flux plat M×255 octets est converti en bits (MSB en premier) et découpé en
**`bpg` blocs LDPC** (`bpg = ⌈M×255×8 / k⌉`) :

| Rate LDPC | k (bits info) | n (bits codeword) | bpg (L1, tous taux) |
|-----------|---------------|-------------------|---------------------|
| 1/2       | 1 260         | 2 520             | 5                   |
| 2/3       | 1 680         | 2 520             | 5                   |
| 3/4       | 1 890         | 2 520             | 5                   |
| 5/6       | 2 100         | 2 520             | 5                   |

*Note : pour L1, les 4 taux donnent bpg=5 car les valeurs de M et k sont choisies de façon cohérente.*

Chaque bloc de k bits est encodé → **2520 bits** (n fixe pour tous les taux, z=210).

Les blocs LDPC défaillants sont transmis au RS comme **effacements** via les ensembles d'effacement
par codeword, calculés depuis la position du bloc dans le flux plat.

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

Le nombre maximal de symboles OFDM par super-frame est limité à **1400**
(`MAX_DATA_SYMS_PER_FRAME`) pour contenir la dérive d'horloge. Au-delà, le payload est découpé
en plusieurs super-frames successives.

Le mode header encode un champ `packet_offset` (**12 bits**, max 4095) indiquant le numéro du
premier paquet RS de la super-frame. Le récepteur réassemble les super-frames dans l'ordre.

### Nombre de paquets par super-frame (niveau L1)

| Modulation | Rate | M  | bpg | Syms/groupe | Groupes | Paquets | Payload/frame |
|------------|------|----|-----|-------------|---------|---------|---------------|
| BPSK       | 1/2  | 3  | 5   | 200         | 7       | 21      | ~4 KB         |
| QPSK       | 2/3  | 4  | 5   | 100         | 14      | 56      | ~10 KB        |
| 16-QAM     | 3/4  | 4  | 5   | 50          | 28      | 112     | ~20 KB        |
| 64-QAM     | 3/4  | 4  | 5   | 34          | 41      | 164     | ~30 KB        |
| 64-QAM     | 5/6  | 5  | 5   | 34          | 41      | 205     | ~38 KB        |

---

## Exemple complet : 64-QAM R3/4 L1, payload = 100 000 octets

```
100 000 octets payload (L1 → rs_k=191)
  └─► 524 paquets RS (dernier zéro-paddé)
        └─► M=4, bpg=5 → groupes de 4 codewords RS + 5 blocs LDPC
              ceil(524/4) = 131 groupes × 5 blocs = 655 blocs LDPC
              655 × 2520 = 1 650 600 bits encodés
              ceil(1 650 600 / 378) = 4 367 symboles OFDM de données
              → max_pkt=164 → 4 super-frames : 164+164+164+32 paquets
```

Chaque super-frame (164 paquets) :

```
2×ZC (preamble) + header + 1367 data syms + 113 resync ZC + EOT
= 1484 symboles × 288 échantillons / 8000 Hz ≈ 53 s par super-frame
```

---

## Structure de la super-frame

```
┌──────┬──────┬────────┬─ data ──┬── re-sync ──┬─ data ──┬─────┐
│ ZC#1 │ ZC#2 │ header │ D×12   │ ZC (resync) │ D×…    │ EOT │
└──────┴──────┴────────┴─────────┴─────────────┴─────────┴─────┘
```

Le re-sync ZC est optionnel (activé via `has_resync`), inséré toutes les 12 trames de données
pour les transmissions longues.

L'EOT transporte le **CRC-32/IEEE-802.3** calculé sur le flux `groups×M×rs_k` octets assemblé
par le récepteur (incluant les paquets de bourrage à zéro).

Voir [[Resync-et-correction-de-derive]] pour le mécanisme de synchronisation continue.
