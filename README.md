╔═══════════════════════════════════════════════════════════════════════════════════╗
║ ZeMosaic / ZeSeestarStacker Project                                               ║
║                                                                                   ║
║ Auteur  : Tinystork, seigneur des couteaux à beurre (aka Tristan Nauleau)         ║
║ Partenaire : J.A.R.V.I.S. (/ˈdʒɑːrvɪs/) — Just a Rather Very Intelligent System   ║
║              (aka ChatGPT, Grand Maître du ciselage de code)                      ║
║                                                                                   ║
║ Licence : GNU General Public License v3.0 (GPL-3.0)                               ║
║                                                                                   ║
║ Description :                                                                     ║
║   Ce programme a été forgé à la lueur des pixels et de la caféine,                ║
║   dans le but noble de transformer des nuages de photons en art                   ║
║   astronomique. Si vous l’utilisez, pensez à dire “merci”,                        ║
║   à lever les yeux vers le ciel, ou à citer Tinystork et J.A.R.V.I.S.             ║
║   (le karma des développeurs en dépend).                                          ║
║                                                                                   ║
║ Avertissement :                                                                   ║
║   Aucune IA ni aucun couteau à beurre n’a été blessé durant le                    ║
║   développement de ce code.                                                       ║
╚═══════════════════════════════════════════════════════════════════════════════════╝


# ZeQualityMT — Master Tile Quality Gate

Un petit utilitaire Python pour analyser des *master tiles* (FITS / PNG / TIFF) et décider si
elles sont acceptables pour l'assemblage mosaïque. Le coeur est `quality_metrics(arr, ...)`
qui calcule plusieurs métriques d'image et produit un score (plus petit = meilleur).

## Contenu
- `zequalityMT.py` — script unique contenant :
  - `quality_metrics(arr, edge_band=64, k_sigma=2.5, erode_px=3, galaxy_protect=True)`
  - `run_cli(paths, threshold=0.48, move_rejects=False, ...)`
  - `QualityGUI` — interface Tk pour inspection interactive
- `quality_manifest.json` — exemple de sortie (liste accepted / rejected / scores)

## But
Filtrer automatiquement les tuiles maîtres de mauvaise qualité (bord sombre, artefacts, coins vides,
densité d'étoiles inégale, etc.) tout en restant "edge-friendly" (ne pas rejeter automatiquement
les tuiles qui ont de grands objets étendus proches des bords).

## Exigences
- Python 3.7+
- Dépendances optionnelles (améliorent la fonctionnalité):
  - `numpy` (obligatoire)
  - `Pillow` (lecture PNG/TIFF, affichage GUI)
  - `astropy` (lecture/écriture FITS et ajout d'en-têtes)
  - `scipy` (meilleure détection d'objets / détection d'étoiles / morphologie)
  - `tkinter` (pour `--gui`)

Le script fonctionne sans Pillow/Astropy/SciPy mais avec des fonctionnalités réduites (voir code
pour les comportements de repli).

## Utilisation — CLI (PowerShell)

Analyser un dossier et déplacer les fichiers rejetés dans `rejected_by_quality/` (racine commune) :

```powershell
python zequalityMT.py .\example --threshold 0.48 --move-rejects
```

Analyser un ou plusieurs fichiers explicites :

```powershell
python zequalityMT.py path\to\file1.fits path\to\file2.png --threshold 0.45
```

Options importantes :
- `--threshold <float>` : seuil de qualité (par défaut `0.48`). Score <= seuil → acceptée (sauf override).
- `--move-rejects` : déplace automatiquement les fichiers rejetés vers `rejected_by_quality/`.
- `--edge-band <int>` : largeur (px) de la bande de bord utilisée pour calculs (par défaut `64`).
- `--k-sigma <float>` : paramètre de détection de ciel (par défaut `2.5`).
- `--erode-px <int>` : érosion appliquée au masque ciel pour robustesse (par défaut `3`).
- `--gui` : lance l'interface Tk GUI (nécessite `tkinter`).

Le CLI écrit toujours `quality_manifest.json` dans le répertoire courant avec la forme :
```
{
  "accepted": [...],
  "rejected": [...],
  "scores": { "path": score, ... }
}
```

## GUI
Lancer :

```powershell
python zequalityMT.py --gui
```

La GUI permet d'ouvrir une tuile, d'afficher le score et les métriques, d'ajuster les paramètres
et de lancer un batch sur un dossier en affichant une barre de progression.

## Utilisation programmatique
Importer et appeler depuis un autre script :

```python
from zequalityMT import quality_metrics, run_cli

# Sur un array numpy (HxWx3 float32, valeurs [0..1])
m = quality_metrics(arr, edge_band=64, k_sigma=2.5, erode_px=3)
print(m['score'], m['CC'], m['EOC'])

# Batch depuis Python
manifest = run_cli(['path/to/tiles'], threshold=0.48, move_rejects=True)
```

## Métriques importantes
Le dictionnaire retourné par `quality_metrics` contient entre autres :
- `CC` (coverage of useful sky), `ED` (edge disparity), `SC` (sector completeness), `NBR` (nan/zero border ratio),
  `BU` (background uniformity), `SDED` (star density edge deficit), `CEC` (chroma edge cast),
  `EOC` (extended object coverage), `TRL` (trailiness), `CER` (corner emptiness ratio) et `score`.

La fonction `_accept_override(m, thr)` applique une règle "edge-friendly" qui peut accepter
quelques tuiles malgré un score supérieur au seuil — gardez-la à jour si vous modifiez
le calul du score ou les poids adaptatifs.

## FITS — En-têtes ajoutés
Si `astropy` est installé et que le fichier traité est un FITS, `run_cli` ajoute/écrit les clés :
- `ZMT_QS` : score (float)
- `ZMT_QBD` : 1 si rejeté, 0 sinon
- `ZMT_EOC` : couverture d'objet étendu
- `ZMT_TRL` : trailiness
- `ZMT_CER` : corner emptiness ratio

## Conseils pour modifier le scoring
- Les poids sont adaptatifs selon `EOC` dans `quality_metrics`; si vous changez les heuristiques,
  mettez à jour `_accept_override` en conséquence.
- Préservez l'utilisation de `BufferPool` (fonctions `borrow` / `release`) pour éviter des
  allocations récursives lourdes dans les boucles.

## Licence
GPL-3.0 (réutiliser en respectant la licence dans l'en-tête du fichier).

