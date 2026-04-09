# Découpage du payload pour la transmission

La chaîne complète, couche par couche.

---

## 1. Découpage en paquets RS

Le payload est découpé en paquets de `rs_k` octets, selon le niveau RS choisi :

| Niveau | RS params   | rs_k (octets/paquet) | Parité (2t) | Taille max (4095 paquets) |
|--------|-------------|----------------------|-------------|--------------------------|
| L0     | RS(255,239) | 239                  | 16 octets   | ~956 KB                  |
| L1     | RS(255,191) | 191 (**défaut**)     | 64 octets   | ~764 KB                  |
| L2     | RS(255,127) | 127                  | 128 octets  | ~508 KB                  |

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

### Valeurs de M selon le taux LDPC et le niveau RS (IEEE 802.11n, z=81)

| Rate | k    | L0 (2t=16) | L1 (2t=64) | L2 (2t=128) |
|------|------|-----------|-----------|------------|
| 1/2  | 972  | M=8       | M=2       | M=1        |
| 2/3  | 1296 | M=11      | M=3       | M=2        |
| 3/4  | 1458 | M=12      | M=3       | M=2        |
| 5/6  | 1620 | M=13      | M=4       | M=2        |

---

## 3. Encodage LDPC — k bits/bloc, n=1944 (IEEE 802.11n)

Le flux plat M×255 octets est converti en bits (MSB en premier) et découpé en
**`bpg` blocs LDPC** (`bpg = ⌈M×255×8 / k⌉`) :

### bpg par niveau RS

| Rate | k    | L0  | L1  | L2  |
|------|------|-----|-----|-----|
| 1/2  | 972  | 17  | 5   | 3   |
| 2/3  | 1296 | 18  | 5   | 4   |
| 3/4  | 1458 | 17  | 5   | 3   |
| 5/6  | 1620 | 17  | 6   | 3   |

Chaque bloc de k bits est encodé → **1944 bits** (n fixe pour tous les taux, z=81).

---

## 4. Tolérance aux effacements LDPC

Pour chaque groupe de bpg blocs LDPC, **1 bloc peut être déclaré défaillant** et le RS
récupère malgré tout, pour tous les niveaux et taux.

Le paramètre M est précisément dimensionné pour cela :

```
⌈k / (8×M)⌉ ≤ RS_2T   ←  nombre d'octets d'effacement par codeword RS pour 1 bloc perdu
```

### Détail de la marge d'effacement par configuration

| Niveau | Rate | M | bpg | Effacements/bloc/cw | Capacité RS (2t) | Marge |
|--------|------|---|-----|---------------------|------------------|-------|
| L0     | R1/2 | 8 | 17  | 16 octets           | 16               | 0     |
| L0     | R2/3 |11 | 18  | 15 octets           | 16               | 1     |
| L0     | R3/4 |12 | 17  | 16 octets           | 16               | 0     |
| L0     | R5/6 |13 | 17  | 16 octets           | 16               | 0     |
| L1     | R1/2 | 2 | 5   | 61 octets           | 64               | 3     |
| L1     | R2/3 | 3 | 5   | 54 octets           | 64               | 10    |
| L1     | R3/4 | 3 | 5   | 61 octets           | 64               | 3     |
| L1     | R5/6 | 4 | 6   | 51 octets           | 64               | 13    |
| L2     | R1/2 | 1 | 3   | 122 octets          | 128              | 6     |
| L2     | R2/3 | 2 | 4   | 81 octets           | 128              | 47    |
| L2     | R3/4 | 2 | 3   | 92 octets           | 128              | 36    |
| L2     | R5/6 | 2 | 3   | 102 octets          | 128              | 26    |

La **marge** résiduelle (capacité RS non consommée par les effacements) absorbe des erreurs RS
supplémentaires (bits faux dans un bloc LDPC "OK" mais non corrigé à 100%).

Résumé :
- **L0** : marge quasi-nulle → fiabilité maximale uniquement si LDPC converge
- **L1** : marge modérée (3–13 octets) → protection contre la plupart des cas
- **L2** : grande marge (6–47 octets) → tolère à la fois des blocs perdus **et** des erreurs résiduelles

---

## 5. Modulation OFDM — 63 sous-porteuses de données

Les bits LDPC encodés sont découpés en tranches de `63 × bps` bits, chacune formant un symbole OFDM :

| Modulation | bps | Bits/symbole OFDM | SNR min typique |
|------------|-----|-------------------|-----------------|
| BPSK       | 1   | 63                | ~4 dB           |
| QPSK       | 2   | 126               | ~7 dB           |
| 16-QAM     | 4   | 252               | ~12 dB          |
| 32-QAM     | 5   | 315               | ~15 dB          |
| 64-QAM     | 6   | 378               | ~18 dB          |

---

## 6. Débit utile — synthèse par niveau RS

Débit asymptotique (grands payloads) en octets/s de payload :

| Modulation | Rate | L0       | L1       | L2      |
|------------|------|----------|----------|---------|
| BPSK       | R1/2 | ~101 B/s | ~68 B/s  | ~38 B/s |
| QPSK       | R2/3 | ~263 B/s | ~204 B/s | ~114 B/s|
| 16-QAM     | R3/4 | ~604 B/s | ~408 B/s | ~294 B/s|
| 32-QAM     | R3/4 | ~759 B/s | ~513 B/s | ~371 B/s|
| 64-QAM     | R3/4 | ~905 B/s | ~612 B/s | ~441 B/s|
| 64-QAM     | R5/6 | ~981 B/s | ~685 B/s | ~441 B/s|

Temps de transmission d'une image 100 KB :

| Modulation | Rate | L0        | L1        | L2        |
|------------|------|-----------|-----------|-----------|
| BPSK       | R1/2 | ~16.5 min | ~24 min   | ~44 min   |
| QPSK       | R2/3 | ~6.3 min  | ~8.2 min  | ~14.6 min |
| 16-QAM     | R3/4 | ~2.8 min  | ~4.1 min  | ~5.7 min  |
| 64-QAM     | R3/4 | ~1.8 min  | ~2.7 min  | ~3.8 min  |
| 64-QAM     | R5/6 | ~1.7 min  | ~2.4 min  | ~3.8 min  |

*Formule : débit = M×rs_k×8 bits / (⌈bpg×n / (bps×63)⌉ × 288/8000 s)*

---

## 7. Multi-super-frames pour les grands payloads

Le nombre maximal de symboles OFDM par super-frame est limité à **1400**
(`MAX_DATA_SYMS_PER_FRAME`) pour contenir la dérive d'horloge. Au-delà, le payload est découpé
en plusieurs super-frames successives.

Le mode header encode un champ `packet_offset` (**12 bits**, max 4095) indiquant le numéro du
premier paquet RS de la super-frame. Le récepteur réassemble les super-frames dans l'ordre.

### Nombre de paquets par super-frame (niveau L1)

| Modulation | Rate | M  | bpg | Syms/groupe | Groupes | Paquets | Payload/frame |
|------------|------|----|-----|-------------|---------|---------|---------------|
| BPSK       | 1/2  | 2  | 5   | 155         | 9       | 18      | ~3.4 KB       |
| QPSK       | 2/3  | 3  | 5   | 78          | 17      | 51      | ~9.7 KB       |
| 16-QAM     | 3/4  | 3  | 5   | 39          | 35      | 105     | ~20 KB        |
| 64-QAM     | 3/4  | 3  | 5   | 26          | 53      | 159     | ~30 KB        |
| 64-QAM     | 5/6  | 4  | 6   | 31          | 45      | 180     | ~34 KB        |

---

## Exemple complet : 64-QAM R3/4 L1, payload = 100 000 octets

```
100 000 octets payload (L1 → rs_k=191)
  └─► 524 paquets RS (dernier zéro-paddé)
        └─► M=3, bpg=5 → groupes de 3 codewords RS + 5 blocs LDPC
              ceil(524/3) = 175 groupes × 5 blocs = 875 blocs LDPC
              875 × 1944 = 1 701 000 bits encodés
              ceil(1 701 000 / 378) = 4 500 symboles OFDM de données
              → max_pkt=159 → 4 super-frames : 159+159+159+47 paquets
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
