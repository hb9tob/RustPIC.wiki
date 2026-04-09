# Pipeline audio TX/RX — rééchantillonnage et scan

Le codec RustPIC travaille en interne à **8 kHz** (OFDM fs=8000 Hz, FFT=256, CP=32).
L'entrée/sortie radio utilise **48 kHz** (carte son standard). Cette page documente
la chaîne de conversion et la logique de scan du récepteur.

---

## 1. TX — suréchantillonnage 8 → 48 kHz

### Méthode : plus proche voisin (repeat × 6)

Chaque échantillon 8 kHz est répété 6 fois :

```
out[n*6 + k] = in[n]   pour k ∈ {0,1,2,3,4,5}
```

### Pourquoi pas l'interpolation linéaire ?

L'interpolation linéaire crée un filtre FIR non-symétrique à phase non-linéaire.
Combiné avec la moyenne glissante du récepteur, le filtre résultant est
**tourné vers l'avenir** :

```
out[n] = (21/36)·x[n] + (15/36)·x[n+1]
```

Au dernier échantillon de chaque symbole OFDM, `x[n+1]` appartient au symbole
*suivant* → contamination inter-symboles → SNR pilote limité à ~30 dB →
LDPC défaillant sur 16-QAM / 64-QAM sans resync.

### Propriété du plus proche voisin

Nearest-neighbour × moyenne glissante (box-average) = **identité** :

```
box_avg(repeat_6(x))[n] = mean(x[n], x[n], …, x[n])  [6 fois] = x[n]
```

Le aller-retour loopback est exact à la précision flottante (SNR mesuré > 90 dB).

---

## 2. RX — décimation 48 → 8 kHz

### Méthode : FIR 13 taps, fenêtre de Hamming, fc = 4 kHz

| Paramètre | Valeur |
|-----------|--------|
| N taps | 13 |
| Fréquence de coupure | 4 000 Hz (Nyquist 8 kHz) |
| Fenêtre | Hamming |
| Retard de groupe | 6 échantillons @ 48 kHz = 1 échantillon @ 8 kHz |
| Atténuation stopband | > 40 dB |

Coefficients (normalisés, somme = 1) :

```
h = [ 0.000000,
      0.005340, 0.025310, 0.067900, 0.125750, 0.176970,
      0.197480,
      0.176970, 0.125750, 0.067900, 0.025310, 0.005340,
      0.000000 ]
```

`H[0] = H[12] = 0` (zéros du sinus cardinal) : les deux taps « futuristes »
ne contribuent pas. Le filtre est donc **purement rétrospectif** aux frontières
des symboles OFDM.

### Formule d'application

Pour l'échantillon de sortie n (correspondant à l'instant `center = n × 6`) :

```
out[n] = Σ_{k=0}^{12}  h[k] · src[center - k + 6]
```

### Comportement aux frontières de symboles OFDM

Avec le suréchantillonnage nearest-neighbour côté TX, la sortie du filtre
aux positions entières vaut :

```
out[n] ≈ 0.599·x[n] + 0.401·x[n-1]
```

Ce terme `x[n-1]` (le dernier échantillon du symbole précédent) est absorbé par le
**préfixe cyclique** (CP = 32 échantillons @ 8 kHz). Aucun contenu du symbole
futur n'entre dans la fenêtre FFT.

Le retard de groupe d'1 échantillon @ 8 kHz est lui aussi absorbé par le CP.

### Utilité pour les entrées carte son réelles

Sans filtre anti-repliement, la moyenne glissante (box-average) a une atténuation
stopband nulle pour les harmoniques de 8 kHz/6 = 1,33 kHz. Voix et bruit entre
4–24 kHz se replient directement dans la bande OFDM (312–2531 Hz), dégradant
sévèrement le SNR.

Le FIR Hamming assure > 40 dB d'atténuation au-dessus de 4 kHz, rendant le
récepteur utilisable avec un flux audio réel.

---

## 3. Format du payload — nom de fichier embarqué

Le TX inclut le nom de fichier (basename) dans l'en-tête du payload :

```
[ 4 octets : data_len  (LE u32) ]
[ 1 octet  : name_len           ]
[ N octets : nom de fichier     ]   (basename uniquement, max 255 octets)
[ data_len octets : données     ]
```

Le RX extrait et sanitise le nom (basename uniquement, caractères `/\0` remplacés
par `_`) avant d'écrire le fichier de sortie. En cas de collision de noms dans le
répertoire de sortie, un suffixe `_2`, `_3`, … est ajouté.

---

## 4. Scan multi-transmission

Le récepteur balaye **toute la durée** du fichier WAV à la recherche de préambules :

```
while search_start + 3·SYMBOL_LEN ≤ len(audio):
    window = audio[search_start : search_start + SCAN_WINDOW]
    sync = ZcCorrelator.find_sync(window)
    if Err:
        search_start += SYMBOL_LEN    // glissement de 288 échantillons (36 ms @ 8 kHz)
        continue
    // décode la transmission complète
    // après complétion : réinitialise l'état, continue le scan
```

`SCAN_WINDOW = 4 × SYMBOL_LEN = 1152 échantillons` est suffisant pour le
corrélateur ZC et assez court pour ne jamais inclure le premier ZC de resync
(qui se trouve à 15 × SYMBOL_LEN du vrai préambule).

Plusieurs transmissions successives — séparées par du silence, de la parole ou
du bruit — sont toutes décodées en un seul passage. Un affichage de progression
(`Scanning: XX%`) est émis sur stderr pendant les périodes sans signal.

---

## 5. Résumé des propriétés de la chaîne audio

| Propriété | Loopback WAV | Carte son réelle |
|-----------|-------------|-----------------|
| Distorsion de phase TX→RX | Aucune (identité) | Aucune (FIR symétrique) |
| Anti-repliement 4–24 kHz | N/A (signal propre) | > 40 dB (FIR Hamming) |
| Contamination inter-symboles | Aucune | Aucune (H[0]=H[12]=0) |
| Retard de groupe | 1 éch. @ 8 kHz | 1 éch. @ 8 kHz (dans CP) |
| SNR pilote mesuré (loopback) | > 90 dB | Limité par le canal radio |
