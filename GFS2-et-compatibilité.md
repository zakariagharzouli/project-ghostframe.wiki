# GFS2 et limites de compatibilité

## Une capture et ses étapes

Le lecteur récupère des coordonnées, notes et durées encodées sous forme de pixels dans le JPEG. La bande GFS2 contient trois tuiles de données et une tuile de parité. À partir de trois tuiles valides, une tuile de données manquante peut être reconstruite par XOR. CRC-32 contrôle l’intégrité du contenu récupéré.

## Vérifier un passage par un service

1. Ouvrir localement le JPEG exporté dans Replay et contrôler la séquence attendue.
2. Après le traitement du service, télécharger la version effectivement reçue par le lecteur.
3. L’ouvrir dans Replay et vérifier les notes, l’ordre, les durées et la position des clics. Consigner séparément l’acceptation du fichier et le résultat de la lecture.
4. Si la bande a disparu ou que la réduction est sévère, utiliser également l’image d’origine pour diagnostiquer l’écart.

Les essais publiés ont comparé la récupération à surface et charge utiles égales. Ils demandent des données exactes et des clics à deux pixels ou moins. Le lecteur expérimental à deux passes est décrit séparément du lecteur distribué. Les 240 succès sur 240 concernent les cas avec bande de la deuxième tranche ScreenSpot‑Pro dans les transformations locales étudiées.

## Ressources

- [Guide Replay FR](https://github.com/zakariagharzouli/project-ghostframe/blob/main/web/replay/README.md) · [Guide EN](https://github.com/zakariagharzouli/project-ghostframe/blob/main/web/replay/README.en.md)
- [Benchmark](https://github.com/zakariagharzouli/project-ghostframe/blob/main/web/replay/benchmark.md) · [Validation ScreenSpot‑Pro](https://github.com/zakariagharzouli/project-ghostframe/blob/main/web/replay/holdout.md)
- [Prépublication et fichiers de reproduction](https://zenodo.org/records/24490921) · [Galerie technique](https://github.com/zakariagharzouli/project-ghostframe/tree/main/docs/media)
