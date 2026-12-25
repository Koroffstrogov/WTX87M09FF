# Bosch WTX87M09FF/03 · Atelier 3D du sèche-linge

Simulation 3D interactive en français, réalisée avec Babylon.js. Elle illustre la rotation du tambour, la transmission à deux courroies et l’accès à la turbine arrière, ainsi que les échanges de chaleur et la circulation de l’air, sans simuler un programme complet.

## Utilisation

[Ouvrir l’atelier 3D](https://atelier-tambour-bosch.koroff.chatgpt.site/)

Télécharger [index.html](./index.html) avec le bouton **Download raw file** de GitHub, puis ouvrir le fichier dans un navigateur compatible WebGL. La simulation fonctionne hors ligne.

- **Pièces · Ensemble · Ouvert** est la vue d’accueil. Les 23 fiches se filtrent par famille avec Mécanique, Séchage et PAC (pompe à chaleur). Choisis un repère ou une ligne du catalogue pour identifier une pièce. Les boutons « Cadrer » et « Isoler » permettent de l’observer en 3D.
- **Socle** masque le tambour et la carrosserie. Les repères 13 à 18 montrent le groupe frigorifique, la filtration et la collecte d’eau. Les repères 19 à 21 détaillent le connecteur du moteur, le condensateur électrique et le faisceau du compresseur. Le tracé caché des fils est approximatif et ne décrit aucun brochage.
- **Circuit d’air** et **Fluide frigorigène** sous les fiches ouvrent l’animation à l’étape correspondante. « Retour à l’atelier » conserve la sélection.
- **[Fluide frigorigène](https://atelier-tambour-bosch.koroff.chatgpt.site/#pac)** — lance « Suivre le fluide » pour parcourir le circuit du R290. La coupe et la vue 3D montrent le compresseur, le condenseur, le détendeur et l’évaporateur. Tu peux masquer l’air pour isoler les flèches du fluide. La coupe fonctionne sans WebGL. Le trajet des tubes est schématique et le type exact de détendeur reste à confirmer.
- **[Air](https://atelier-tambour-bosch.koroff.chatgpt.site/#air)** — la coupe animée montre la circulation dans le tambour, la récupération des peluches dans le socle, le refroidissement, la condensation de l’eau et le réchauffage. « Suivre l’air » fait parcourir la boucle à un point blanc. Le bouton 3D, disponible avec WebGL, montre les flèches sur la maquette orientable. Les essais « Sans turbine » et « Sans pompe à chaleur » isolent les rôles de chaque système. Les vitesses et le tracé des conduits sont indicatifs.
- **[Feutre avant](https://atelier-tambour-bosch.koroff.chatgpt.site/#feutre-avant)** (0405, 00649045) et **[feutre arrière](https://atelier-tambour-bosch.koroff.chatgpt.site/#feutre-arriere)** (0404, 00652500). Choisis « Gauche » ou « Droite » en te plaçant face au hublot. « Jonction » masque le montant et agrandit la zone de contact. L’[éclaté](https://atelier-tambour-bosch.koroff.chatgpt.site/#feutre-avant-eclate) écarte les anneaux pour les situer. Le turquoise et l’orange sont des couleurs de repérage. Les cibles désignent des zones à éclairer, dont la visibilité réelle dépend du bâti. Garde la machine débranchée et le tambour à l’arrêt. Ne glisse rien dans les fentes.
- **[Palier sans cache](https://atelier-tambour-bosch.koroff.chatgpt.site/#palier-nu)** et **[revers du cache](https://atelier-tambour-bosch.koroff.chatgpt.site/#interieur-cache)**. Les deux vis horizontales disparaissent avec le cache dans la vue « Sans cache ». Le circlip et les deux vis verticales restent en place. Les dépôts représentés sur le revers reprennent une observation visuelle sans identifier leur origine. Les onze vues restent accessibles sans WebGL.
- **[Arrière ouvert](https://atelier-tambour-bosch.koroff.chatgpt.site/#arriere)** — la tôle présente trois fenêtres sur le fond perforé du tambour. Les vues rapprochées du [palier](https://atelier-tambour-bosch.koroff.chatgpt.site/#palier), de la [turbine](https://atelier-tambour-bosch.koroff.chatgpt.site/#turbine) et du [guide d’air](https://atelier-tambour-bosch.koroff.chatgpt.site/#guide-air) restent accessibles en vues fixes sans WebGL.
- **[Carter](https://atelier-tambour-bosch.koroff.chatgpt.site/#carter)** — sept étapes en 39 secondes. Lance la lecture ou sélectionne une étape pour l’examiner à l’arrêt. Glisse pour tourner autour du modèle et utilise « Recentrer » pour revenir à la vue guidée. Le bouton 1× active le ralenti.
- **Indices simulés** — afficher un objet, une fissure ou une trace de frottement. « Simuler un blocage de la turbine » lance l’essai côté entraînement.
- **Fiche** — dix vues légendées et imprimables du carter et de la turbine. Sans WebGL, le catalogue reste interactif avec des vues fixes, les deux coupes animées et la fiche imprimable du carter.
- **Courroie** — cinq étapes pour visualiser le désaccouplement virtuel. [Ouvrir cette séquence](https://atelier-tambour-bosch.koroff.chatgpt.site/#courroie).
- **Pièces → Face** — alterner les vues Fermé, Ouvert et Mécanique en gardant le même cadrage.
- **[Diagnostic](https://atelier-tambour-bosch.koroff.chatgpt.site/#diagnostic)** — comparer les modes Ensemble relié, Tambour seul et Entraînement seul.

## Limites

Maquette indépendante aux dimensions estimées. Les douze repères turquoise correspondent aux têtes visibles sur les photos. Le nombre total de vis et l’ordre de dépose restent inconnus. La vis centrale reste sur le carter dans la maquette. Son rôle exact reste à confirmer. Le petit guide d’air en plastique se dépose séparément du grand carter isolé. Sur cet exemplaire, les vis hautes du grand carter ont été retirées avec un Torx T20. Pour les vis basses et celles du guide, le marquage S2 de l’embout ne suffit pas à identifier son empreinte. Les quatre vis et la pièce crème du [palier complet 00618931](https://www.bosch-home.com/de/de/product/00618931) restent en place dans la séquence « Carter ».

Les repères 0204, 0209 et 0507 figurent sur les [éclatés du WTX87M09FF/03](https://www.ransomspares.co.uk/parts/brands/bosch/tumble-dryers/wtx87m09ff__03/). La forme du conduit et du joint est estimée à partir d’un [modèle voisin](https://www.hep.phy.cam.ac.uk/~lester/pv/TumbleDryer/ExplodedView-WTX88RH9GB-03.pdf#page=5). Les photos privées ne sont pas incluses. L’outil de comparaison charge la photo localement.

Les points durs sont simulés. Le mouvement de détente et le point d’appui ne sont pas validés pour la variante /03. Cette illustration ne constitue pas une procédure de réparation. Ne jamais alimenter un appareil ouvert.

Babylon.js 8.56.2 est intégré au fichier HTML avec sa licence Apache 2.0 et sa notice.
