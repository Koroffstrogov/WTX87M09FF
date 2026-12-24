# Bosch WTX87M09FF/03 · Cinématique du tambour

Simulation 3D interactive en français, réalisée avec Babylon.js. Elle illustre la rotation du tambour, la transmission à deux courroies et l’accès à la turbine arrière, sans simuler le cycle de séchage.

## Utilisation

[Ouvrir l’atelier 3D](https://atelier-tambour-bosch.koroff.chatgpt.site/)

Télécharger [index.html](./index.html) avec le bouton **Download raw file** de GitHub, puis ouvrir le fichier dans un navigateur compatible WebGL. La simulation fonctionne hors ligne.

- **[Air](https://atelier-tambour-bosch.koroff.chatgpt.site/#air)** — la coupe animée montre la circulation dans le tambour, la récupération des peluches dans le socle, le refroidissement, la condensation de l’eau et le réchauffage. « Suivre l’air » fait parcourir la boucle à un point blanc. Le bouton 3D, disponible avec WebGL, montre les flèches sur la maquette orientable. Les essais « Sans turbine » et « Sans pompe à chaleur » isolent les rôles de chaque système. Les vitesses et le tracé des conduits sont indicatifs.
- **Carter** — six étapes en 32 secondes. Lance la lecture ou sélectionne une étape pour l’examiner à l’arrêt. Glisse pour tourner autour du modèle et utilise « Recentrer » pour revenir à la vue guidée. Le bouton 1× active le ralenti.
- **Indices simulés** — afficher un objet, une fissure ou une trace de frottement. « Simuler un blocage de la turbine » lance l’essai côté entraînement.
- **Fiche** — neuf vues légendées et imprimables du carter et de la turbine. Si WebGL est indisponible, la fiche donne accès à la coupe animée avec le bouton « Circuit de l’air ».
- **Courroie** — cinq étapes pour visualiser le désaccouplement virtuel. [Ouvrir cette séquence](https://atelier-tambour-bosch.koroff.chatgpt.site/#courroie).
- **Pièces → Face** — alterner les vues Fermé, Ouvert et Mécanique en gardant le même cadrage.
- **Diagnostic** — comparer les modes Ensemble relié, Tambour seul et Entraînement seul.

## Limites

Maquette indépendante aux dimensions estimées. Les douze repères turquoise correspondent aux têtes visibles sur les photos. Le nombre total de vis et l’ordre de dépose restent inconnus. La vis centrale reste sur le carter dans la maquette. Son rôle exact et la dépose du conduit avec le carter sont des hypothèses.

Les repères 0204, 0209 et 0507 figurent sur les [éclatés du WTX87M09FF/03](https://www.ransomspares.co.uk/parts/brands/bosch/tumble-dryers/wtx87m09ff__03/). La forme du conduit et du joint est estimée à partir d’un [modèle voisin](https://www.hep.phy.cam.ac.uk/~lester/pv/TumbleDryer/ExplodedView-WTX88RH9GB-03.pdf#page=5). Les photos privées ne sont pas incluses. L’outil de comparaison charge la photo localement.

Les points durs sont simulés. Le mouvement de détente et le point d’appui ne sont pas validés pour la variante /03. Cette illustration ne constitue pas une procédure de réparation. Ne jamais alimenter un appareil ouvert.

Babylon.js 8.56.2 est intégré au fichier HTML avec sa licence Apache 2.0 et sa notice.
