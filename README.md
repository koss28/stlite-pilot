# Pilote stlite — Guide statistique de l'atelier

Expérience : le [Guide statistique de l'atelier](https://github.com/koss28/qhse-analytics-demo)
exécuté **entièrement dans le navigateur** avec [stlite](https://github.com/whitphx/stlite) 1.14.0
(Streamlit sur Pyodide), sans serveur Python.

- https://koss28.github.io/stlite-pilot/ : le guide complet (accueil + 14 pages) ;
- https://koss28.github.io/stlite-pilot/chapitre08/ : le chapitre 8 seul (premier pilote).

Ce dépôt contient uniquement les sites construits (`python stlite_pilot/build.py --target guide`
et `--target chapitre08`, branche `exp/stlite-pilot` du dépôt principal) : ne pas le modifier à
la main.

- `.nojekyll` : sans lui, GitHub Pages ignore les fichiers commençant par `_` (`__init__.py`).
- Toutes les données, personnes et références sont inventées.
