# Re-synchronisation et correction de dérive d'horloge

## Problème

Quand les horloges TX et RX diffèrent de `ppm` parties par million, chaque symbole OFDM reçu est légèrement décalé par rapport à sa position nominale :

```
dérive par symbole = SYMBOL_LEN × ppm / 1 000 000
                   = 288 × 10×10⁻⁶ = 0.00288 échantillons/symbole (à ±10 ppm)
```

Sur 1276 symboles (super-frame 64-QAM R3/4 pour 33 KB) :

```
dérive cumulée max = 1276 × 0.00288 ≈ 3.7 échantillons
```

Sans correction, la fenêtre FFT glisse hors de la fenêtre DFT → inter-symbol interference (ISI) → dégradation catastrophique.

---

## Solution : ZC de re-synchronisation périodique

Le transmetteur insère un symbole ZC identique au préambule toutes les **12 trames de données** (`RESYNC_PERIOD = 12`). Le récepteur :

1. Cherche la position exacte du ZC via corrélation (`find_resync_zc`, fenêtre ±64 échantillons)
2. Réinitialise l'estimation de canal `H[k]` depuis ce ZC
3. Reprend le positionnement des symboles data par **pas entiers** depuis cette position corrigée

### Correction de dérive intra-groupe

Entre deux ZC de resync (12 symboles data), la dérive résiduelle est absorbée par le **suivi EMA des pilotes** dans l'égaliseur (α = 0.1). Cette dérive est au maximum :

```
12 × 0.00288 ≈ 0.035 échantillons → phase max = 2π × 81 × 0.035 / 256 ≈ 0.07 rad ≈ 4°
```

Largement dans la capacité de suivi EMA.

---

## Positionnement entier depuis le ZC (integer-step)

Après avoir trouvé le ZC à la position `found_int` (entier) + `found_frac` (fraction) :

```
position data sym k = found_int + k × SYMBOL_LEN   (k = 1, 2, …, 12)
```

Les pas sont **strictement entiers** depuis `found_int` — pas depuis la position exacte fractionnaire. Cela évite les discontinuités de phase aux frontières d'arrondi qui dégradaient les décisions 16-QAM/64-QAM.

La dérive fractionnaire résiduelle (< 0.035 échantillons sur 12 symboles) est absorbée par le suivi EMA.

---

## Bug corrigé : fenêtre FFT et position floor vs ceil

### Symptôme

Avec un grand payload (≥ ~80 KB en 64-QAM R3/4), la dérive accumulée atteint ±0.5 échantillon en cours de super-frame. À ce moment, `find_resync_zc` peut retourner `found_int = ceil(true_pos)` (l'entier AU-DESSUS de la vraie position) plutôt que `floor(true_pos)`.

Dans ce cas, la fenêtre FFT utilisée pour estimer `H[k]` dépasse la fin de la fenêtre DFT du ZC et empiète sur le **CP du symbole data suivant** → ISI → SNR pilote chute de ~60 dB à ~30 dB → échec LDPC des derniers blocs.

### Règle

La fenêtre FFT doit toujours commencer **dans le préfixe cyclique** du ZC (CP_LEN = 32 échantillons), jamais après la fin de la fenêtre DFT. Cela revient à utiliser `floor(true_pos)` :

```
found_frac ≥ 0  →  found_int = floor(true_pos)  →  lecture dans le CP  ✓
found_frac < 0  →  found_int = ceil(true_pos)   →  lecture dépassant le DFT → ISI  ✗
```

### Fix

```rust
// Utiliser floor(true_pos) même quand le corrélateur retourne ceil
let zc_pos = if found_frac < 0.0 && found_int > 0 {
    found_int - 1
} else {
    found_int
};
// Utiliser zc_pos pour l'estimation de canal ET le positionnement des data syms
last_resync_int = Some((zc_pos, k_sym));
rx.push_symbol(&rx_buf[zc_pos..zc_pos + SYMBOL_LEN]);
```

Le calcul de `rate_est` continue d'utiliser `found_int + found_frac` (la vraie position fractionnaire) pour une estimation précise.

### Résultat

| Payload | Avant fix | Après fix |
|---------|-----------|-----------|
| 80 KB   | 100% ✓   | 100% ✓   |
| 100 KB  | 0% ✗     | 100% ✓   |
| 800 KB  | 0% ✗     | 100% ✓   |

(64-QAM R3/4, 60 dB SNR, ±10 ppm, 50 runs)

---

## Résumé du flux de resync

```
Préambule (ZC#1 + ZC#2)
  └─► channel_estimate_from_zc(ZC#1)    H[k] initial
  └─► origin = ZC#1 position

Boucle data :
  si is_resync :
    find_resync_zc(±64 samples) → (found_int, found_frac)
    zc_pos = found_int - 1  si found_frac < 0  sinon found_int
    resync_from_zc(rx_buf[zc_pos..])   → réinitialise H[k]
    last_resync_int = (zc_pos, k_sym)
    rate_est = k_sym×SYMBOL_LEN / (found_int+found_frac - origin)

  sinon (data symbol) :
    actual_pos = last_resync_int.pos + (k_sym - last_resync_int.k) × SYMBOL_LEN
    equalizer.process(rx_buf[actual_pos..])
      → suivi EMA pilotes (α=0.1)
      → correction de phase drift si timing_drift_per_sym ≠ 0
```
