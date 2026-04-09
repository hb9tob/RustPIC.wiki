# LDPC IEEE 802.11n et RS M-entrelacé

## Choix du code LDPC — IEEE 802.11n (z=81, n=1944)

Les codes QC-LDPC requièrent des décalages (shifts) bien répartis sur [0..z-1] pour garantir
un bon girth dans le graphe de Tanner. Un code maison avec des shifts limités à [0..15] pour
z=81 ou z=210 crée de nombreux cycles courts → convergence BP dégradée.

**Solution adoptée : codes IEEE 802.11n-2009, Annexe R, z=81**

| Paramètre | Valeur |
|-----------|--------|
| z (circulant) | 81 |
| n_b (colonnes protographe) | 24 |
| n (longueur codeword) | 1944 |
| Shifts | PEG-optimisés, spans [0..80] |

Les 4 taux partagent le même n=1944, seul k varie :

| Rate | k (bits info) | m (bits parité) | n    |
|------|---------------|-----------------|------|
| 1/2  | 972           | 972             | 1944 |
| 2/3  | 1 296         | 648             | 1944 |
| 3/4  | 1 458         | 486             | 1944 |
| 5/6  | 1 620         | 324             | 1944 |

**Gain mesuré par rapport aux codes maison z=21 : +3 dB** (100% CRC OK à 18 dB au lieu de 21 dB,
64-QAM R3/4, 100 KB, ±10 ppm).

---

## Solution : entrelacement M-voies des codewords RS

Avec k=972..1620, un bloc LDPC défaillant cause 122..203 octets d'effacements consécutifs dans
le flux plat. La capacité RS_2T (16..128 octets selon le niveau) serait dépassée.

On traite les codewords RS par **groupes de M** en entrelacant leurs octets :

```
flat[b] = codeword[b % M][b / M]   pour b ∈ [0 .. M×RS_N)
```

Un bloc LDPC défaillant touche `⌈k/8⌉` octets consécutifs dans le flux plat, répartis sur
**M codewords** à raison de `⌈k/(8M)⌉` octets chacun.

La contrainte de correction est satisfaite si :

```
⌈k/(8M)⌉ ≤ RS_2T
```

On choisit donc :

```
M = ⌈ ⌈k/8⌉ / RS_2T ⌉
```

---

## Calcul de bpg (blocs LDPC par groupe RS)

```
bpg = ⌈M × RS_N × 8 / k⌉
```

Le groupe RS (M codewords × RS_N=255 octets = M×2040 bits) est découpé en `bpg` blocs LDPC de k bits.
Le dernier bloc peut être partiellement rempli (zéros de bourrage).

### Valeurs pour RS L1 (RS_N=255, RS_2T=64) avec 802.11n

| Rate | k    | M | bpg | Bits utiles | Bits LDPC | Overhead |
|------|------|---|-----|-------------|-----------|---------|
| 1/2  | 972  | 2 | 5   | 4 080       | 4 860     | 19.1 %  |
| 2/3  | 1296 | 3 | 5   | 6 120       | 6 480     | 5.9 %   |
| 3/4  | 1458 | 3 | 5   | 6 120       | 7 290     | 19.1 %  |
| 5/6  | 1620 | 4 | 6   | 8 160       | 9 720     | 19.1 %  |

---

## Performance du décodeur RREF

La construction du code (RREF pour isoler les bits systématiques) nécessite une réduction
de Gauss-Jordan sur une matrice H de taille m×n bits.

**Optimisation : lignes packées en mots u64**

```
mots par ligne = ⌈1944/64⌉ = 31 mots u64
opérations u64 par RREF (R1/2) ≈ 31 × 972 × 972/2 ≈ 14.6 M XOR 64 bits ≈ 4 ms
```

---

## Mode header — champ rs_level

Les bits 5-6 du mode header encodent le niveau RS :

```
bits 0-2 : modulation  (3 bits)
bits 3-4 : ldpc_rate   (2 bits)
bits 5-6 : rs_level    (2 bits)  ← 0=L0, 1=L1, 2=L2
bits 7   : has_resync  (1 bit)
bits 8-19: total_packet_count (12 bits, max 4095)
bits 20-31: packet_offset     (12 bits, max 4095)
bits 32-47: CRC-16/CCITT
bits 48-71: diversité (bits 0-23 répétés)
```

---

## Efficacité spectrale globale

Efficacité = `rs_k / RS_N × rate_LDPC × bps` (bits d'info par bit RF) :

| Mode        | L0 (RS 239/255) | L1 (RS 191/255) | L2 (RS 127/255) |
|-------------|-----------------|-----------------|-----------------|
| BPSK R1/2   | 0.47            | 0.37            | 0.25            |
| QPSK R3/4   | 1.40            | 1.12            | 0.75            |
| 16-QAM R3/4 | 2.81            | 2.24            | 1.49            |
| 64-QAM R5/6 | 4.94            | 3.95            | 2.63            |
