# Project Ghostframe

[Comprendre GFS2 et vérifier une conversion](https://github.com/zakariagharzouli/project-ghostframe/wiki/GFS2-et-compatibilit%C3%A9)

Deux parcours pour travailler avec des images qui passent par des conversions. **Ghostframe Replay** rejoue les annotations d’une capture. **Project Ghostframe pour Python** crée et inspecte des PNG/APNG pour les expériences de recherche.

## Rejouer une capture

1. Télécharger le fichier HTML autonome des versions GitHub et l’ouvrir dans un navigateur moderne, ou lancer la commande npm ci-dessous avec Node.js 22+.
2. Charger une capture, placer les repères dans l’ordre et ajouter les notes ou durées.
3. Exporter le JPEG. Pour relire les étapes, ouvrir ce fichier dans **Rejouer** dans l’application.

~~~sh
npx --yes --package @residual-labs/ghostframe-replay ghostframe-replay
~~~

La vue standard du JPEG est une capture avec une bande de données. Le lecteur local extrait la séquence et affiche ses annotations. Les limites de recompression, recadrage et redimensionnement sont documentées dans le guide et dans le préprint.

## Examiner un PNG ou un APNG

Avec Python 3.10+ dans un environnement virtuel.

~~~sh
python -m pip install project-ghostframe
python -m ghostframe --help
~~~

Depuis un clone, utiliser **inspect** avec le fichier d’exemple dans `evidence/inputs/apng-a.png`. Les résultats de recherche séparent les octets conservés, les trames réellement livrées et le rendu observable dans le navigateur.

## Guides, exemples et résultats

- [Guide Replay FR](https://github.com/zakariagharzouli/project-ghostframe/blob/main/web/replay/README.md) · [Replay EN](https://github.com/zakariagharzouli/project-ghostframe/blob/main/web/replay/README.en.md)
- [Présentation illustrée](https://github.com/zakariagharzouli/project-ghostframe/tree/main/docs/media) · [Téléchargements HTML](https://github.com/zakariagharzouli/project-ghostframe/releases)
- [Guide Python](https://github.com/zakariagharzouli/project-ghostframe/blob/main/docs/python-package.md) · [Rapport Phase 2](https://github.com/zakariagharzouli/project-ghostframe/blob/main/docs/phase2-results.md)
- [Prépublication GFS2](https://zenodo.org/records/24490921) · [npm](https://www.npmjs.com/package/@residual-labs/ghostframe-replay) · [PyPI](https://pypi.org/project/project-ghostframe/)

**English.** Replay uses a visible raster strip to store ordered annotations in a JPEG. Use the local reader to recover them. The separately distributed Python tools support PNG/APNG research and reproduction.
