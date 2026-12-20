# MEDSIM AI — v1.3 prototype

Application web pédagogique bilingue français/russe, pensée pour mobile et iPhone.

## Fonctions
- Tableau de bord, catalogue de cas et historique local.
- 4 scénarios guidés : syndrome coronarien aigu, suspicion d'embolie pulmonaire, prééclampsie avec signes de gravité, hémorragie du post-partum.
- Interrogatoire, sélection d'examens, décisions de prise en charge et correction pédagogique détaillée.
- Résultats simulés des examens complémentaires affichés selon les examens sélectionnés, avec interprétation bilingue FR/RU.
- Score indicatif transparent, chronomètre, lecture vocale navigateur.
- Export/import JSON de la progression (sauvegarde transférable entre appareils).
- PWA minimale avec cache hors ligne et métadonnées d'installation iOS.
- Catalogue des modules séparé dans `modules/catalog.json` pour préparer l'ajout progressif des cours.

## Lancer
Servir le dossier avec un serveur HTTP local. Pour les fonctions PWA/offline et l'ajout à l'écran d'accueil, déployer sur HTTPS. Sur iPhone : ouvrir le site dans Safari, bouton Partager, puis « Sur l’écran d’accueil ».

## Vérification
La syntaxe JavaScript est contrôlée avec Node.js et le catalogue JSON est validé. Le ZIP est vérifié. Les scénarios et résultats sont pédagogiques et synthétiques; le comportement complet sur Safari iOS doit encore être testé sur appareil. Le comportement complet sur Safari iOS et les scénarios cliniques doivent encore être testés sur appareil et validés pédagogiquement.

## Limites médicales
Prototype pédagogique, non dispositif médical et non système d'aide à la décision clinique. Les cas sont scénarisés et ne reposent pas sur une IA générative. Aucune posologie n'est fournie. Les protocoles, médicaments, doses, critères diagnostiques et conduites à tenir doivent être vérifiés dans les recommandations actuelles et les protocoles institutionnels applicables (Russie/Cameroun selon le lieu de soins). Le module obstétrical doit être rapproché du support universitaire original avant validation pédagogique finale.


### v1.3 — évolution clinique pédagogique
- Ajout d’une restitution de l’évolution après les décisions : stabilisation initiale plausible, risque persistant/aggravation ou risque lié à une action dangereuse.
- Priorités initiales propres à chacun des quatre scénarios (SCA, EP, prééclampsie, hémorragie du post-partum).
- Le moteur ne calcule pas de constantes physiologiques et ne prédit pas l’évolution réelle ; il explique l’impact pédagogique des décisions.

### v2.0 — atelier d’imagerie médicale
- Galerie intégrée de vraies images radiologiques de référence : angioscanner thoracique d’embolie pulmonaire et radiographie thoracique annotée.
- Chaque image comporte son contexte pédagogique, sa provenance et son statut de licence; ouverture en taille originale.
- Images hébergées sur Wikimedia Commons, chargées en ligne (connexion nécessaire). Les résultats des cas simulés restent distincts de ces images de référence.
- Les images ne sont pas attribuées au patient simulé et ne constituent pas un diagnostic.


### v2.1 — visualiseur DICOM local
- Intégration de Cornerstone (licence MIT), dicom-parser et WADO Image Loader pour charger des fichiers DICOM depuis l’appareil.
- Import local de plusieurs fichiers, navigation dans les images d’une série, zoom, déplacement, inversion et réglage simplifié de fenêtre/niveau.
- Métadonnées techniques non identifiantes affichées; aucune transmission des fichiers vers un serveur MEDSIM.
- Module 2D pédagogique uniquement : compatibilité dépendante du transfert syntax et du navigateur; pas de PACS, pas de certification et pas d’usage diagnostique.
