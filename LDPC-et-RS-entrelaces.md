# LDPC z=210 et RS M-entrelacé

## Motivation

Avec z=21 (n=252, k∈{126…210}), un seul bloc LDPC ne transportait que 126 à 210 bits (16–26 octets).
Les gros codewords RS(255,191) étaient découpés en 10–17 petits blocs LDPC, ce qui limitait la
longueur effective du code et donc le gain de codage.

En passant à **z=210** (n=2520, k∈{1260…2100}), on obtient :

- des blocs LDPC ~10× plus longs → meilleur gain de codage, convergence BP plus robuste ;
- un seul bloc porte 158–263 octets, donc un bloc défaillant peut causer jusqu'à 263 effacements
  dans un seul codeword RS(255,191) dont la capacité n'est que 64 — problème à résoudre.

---

## Solution : entrelacement M-voies des codewords RS

Au lieu de traiter les codewords RS un par un, on les traite par **groupes de M** en entrelacant
leurs octets :

```
flat[b] = codeword[b % M][b / M]   pour b ∈ [0 .. M×RS_N)
```

Un bloc LDPC défaillant en position `offset` dans le groupe touche les octets
`[offset×k/8 .. (offset+1)×k/8]` du flux plat, qui se répartissent sur **M codewords** à raison
de `⌈k/(8M)⌉` octets chacun.

La contrainte de correction est satisfaite si :

```
⌈k/(8M)⌉ ≤ RS_2T
```

On choisit donc :

```
M = ⌈ ⌈k/8⌉ / RS_2T ⌉
```

---

## Performance de l'RREF à z=210

La construction du code nécessite une réduction de Gauss-Jordan sur une matrice H de taille
m×n = 1260×2520 bits. En stockage 1 bit/octet, cela représente ~4 milliards d'opérations XOR
par octet (trop lent pour des constructions fréquentes).

**Optimisation : lignes packées en mots u64**

```
mots par ligne = ⌈2520/64⌉ = 40 mots u64
opérations u64 par RREF ≈ 40 × 1260 × 1260/2 ≈ 63 M XOR 64 bits ≈ 16 ms
```

Chaque ligne XOR traite 64 bits en une opération — gain ~64× par rapport au stockage bit-par-octet.

---

## Calcul de bpg (blocs LDPC par groupe RS)

```
bpg = ⌈M × RS_N × 8 / k⌉
```

Le groupe RS (M codewords × RS_N=255 octets = M×2040 bits) est découpé en `bpg` blocs LDPC de k bits.
Le dernier bloc peut être partiellement rempli (zéros de bourrage).

### Valeurs pour RS L1 (RS_N=255, RS_2T=64)

| Rate | k    | M | bpg | Bits utiles | Bits LDPC | Overhead |
|------|------|---|-----|-------------|-----------|---------|
| 1/2  | 1260 | 3 | 5   | 6 120       | 6 300     | 2.9 %   |
| 2/3  | 1680 | 4 | 5   | 8 160       | 8 400     | 2.9 %   |
| 3/4  | 1890 | 4 | 5   | 8 160       | 9 450     | 15.8 %  |
| 5/6  | 2100 | 5 | 5   | 10 200      | 10 500    | 2.9 %   |

---

## Mode header — champ rs_level

Les bits 5-6 du mode header (anciennement MSBs du packet_count) encodent le niveau RS :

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

La réduction du champ packet_count de 13 à 12 bits limite le nombre de paquets à 4095, soit
environ 760 KB en L1 (rs_k=191) — suffisant pour les images cibles.

---

## Efficacité spectrale globale

Efficacité = `rs_k / RS_N × rate_LDPC × bps` (bits d'info par bit RF) :

| Mode        | L0 (RS 239/255) | L1 (RS 191/255) | L2 (RS 127/255) |
|-------------|-----------------|-----------------|-----------------|
| BPSK R1/2   | 0.47            | 0.37            | 0.25            |
| QPSK R3/4   | 1.40            | 1.12            | 0.75            |
| 16-QAM R3/4 | 2.81            | 2.24            | 1.49            |
| 64-QAM R5/6 | 4.94            | 3.95            | 2.63            |
