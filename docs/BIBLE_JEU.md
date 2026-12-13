# Backrooms — Liminal Escape — Bible du jeu

Version documentaire 1.0 · 13 décembre 2026.

> Cette bible consolide le concept et les règles décrits par les sources citées. Une fonction documentée n’est pas une nouvelle validation en jeu. Les pistes ajoutées pour la production sont signalées comme propositions ou critères.

## 1. Vision et promesse

Un survival horror d’exploration liminale où chaque descente demande de comprendre un lieu, rétablir ses relais et atteindre une sortie en maîtrisant lumière, bruit et ressources. Le joueur doit pouvoir reconnaître les dangers, préparer un passage et apprendre d’un échec. La désorientation vient des espaces et des présences ; les objectifs restent compréhensibles.

Le concept conservé dans le dépôt est un jeu autonome HTML5 avec trois zones générées, des menaces à états et plusieurs conclusions. La rédaction présente ce concept documenté ; elle ne prétend pas retrouver mot pour mot une demande initiale absente des sources consultées. [S1]

## 2. Piliers

- **Lieu inconfortable, trajet lisible.** Les couloirs peuvent se ressembler, mais relais, refuges, sorties et repères permettent de reconstruire une route.
- **Furtivité par conséquences.** Courir, éclairer et se cacher modifient ce qu’un ennemi peut détecter.
- **Gestion sous pression.** Santé, batterie, endurance, sang-froid et charge d’impulsion servent des décisions différentes.
- **Échec récupérable.** Le checkpoint de zone permet de reprendre une situation compréhensible ; la connaissance du lieu devient un progrès.
- **Autonomie.** Le jeu reste jouable hors ligne, avec commandes adaptées à l’ordinateur et au tactile.

## 3. Boucle d’une descente

1. Choisir la difficulté et vérifier les commandes.
2. Entrer dans une zone produite à partir d’une graine.
3. Explorer, révéler la carte et reconnaître les accès.
4. Collecter piles, soins ou calmants en évaluant le détour.
5. Restaurer les relais nécessaires.
6. Rejoindre la sortie sans épuiser ses moyens de fuite.
7. Passer à la zone suivante ou reprendre au checkpoint après échec.
8. Enregistrer la conclusion atteinte dans les archives.

Les trois notes facultatives donnent une raison d’explorer au-delà du chemin critique. Elles restent un objectif de connaissance et de découverte ; leur collecte ne justifie pas d’inventer une nouvelle condition de fin sans vérifier les règles existantes. [S1]

## 4. Actions et ressources

| Action ou ressource | Fonction de conception |
|---|---|
| Marche | Traversée contrôlée et observation |
| Course | Gain de distance contre dépense d’endurance et bruit |
| Accroupissement | Déplacement prudent à articuler avec la détection |
| Cachette | Rupture de contact lorsque la situation le permet |
| Lampe et batterie | Information visuelle contre visibilité pour les menaces |
| Impulsion | Réponse d’urgence bornée par sa charge |
| Santé et soins | Capacité à survivre aux erreurs |
| Sang-froid et calmants | Pression psychologique distincte des blessures |

Une récompense de ressource doit modifier un choix réel : allonger l’exploration, traverser une zone exposée ou économiser un outil pour la sortie. Les valeurs d’équilibrage restent dans les sources du jeu ; cette bible n’ajoute pas de réserve ni de seuil caché.

## 5. Monde, génération et objectifs

Chaque descente possède trois zones connectées. La génération doit conserver un chemin vers les relais et la sortie, des positions de départ praticables et des ressources atteignables. Deux cartes différentes doivent proposer des décisions spatiales différentes, et pas seulement un nouvel arrangement décoratif.

**Critères de conception proposés :** un parcours principal identifiable, au moins une occasion de détour à risque, un endroit de reprise de souffle et un retour qui peut être compris sans lire tout le plan. Ces critères servent les prochaines évolutions ; ils ne sont pas un nouveau contenu annoncé comme livré.

## 6. Menaces et tension

Les menaces perçoivent la lumière et le bruit, puis utilisent leurs états pour rechercher ou poursuivre. Un ennemi doit agir sur une information de jeu, et laisser au joueur la possibilité de comprendre pourquoi sa cachette ou sa course a échoué. Les sons directionnels, les silhouettes et les réactions du décor fournissent cette information.

Le rythme alterne exploration, alerte, fuite et récupération. Les moments calmes permettent d’observer et de préparer la prochaine décision. La difficulté règle vitesse, dégâts, consommation et ressources ; elle ne doit pas rendre les règles de sortie ambiguës. [S1]

## 7. Progression et fins

Le périmètre documenté comprend trois issues victorieuses et deux issues d’échec. La bible ne remplace pas leurs conditions exactes par de nouveaux choix arbitraires. Les archives conservent les conclusions découvertes et encouragent une nouvelle descente.

La progression principale est une maîtrise du risque, des routes et de la perception ennemie. Une éventuelle progression permanente supplémentaire devra être une décision explicite et conserver la possibilité de terminer une descente avec son équipement prévu.

## 8. Présentation, son et interface

L’ambiance repose sur des environnements, menaces, effets et sons originaux procéduraux. Le key art d’accueil possède sa provenance dans les assets. Les surfaces répétitives, les éclairages et les bruits doivent créer une identité liminale tout en gardant visibles les objets utiles. [S1][S2]

Le HUD expose les ressources nécessaires à la décision immédiate. La carte et la pause portent le détail. Les sous-titres sonores, le contraste renforcé, le mouvement réduit, les secousses réglables et la pause automatique font partie du périmètre existant. Une option de confort ne doit pas supprimer le seul indice d’un danger.

## 9. Sauvegarde et continuité

La partie active est enregistrée automatiquement aux collectes, seuils et pauses. Un checkpoint au début de la zone permet la reprise après échec. La graine, les objectifs, ressources et faits accomplis doivent rester cohérents à la restauration ; recharger ne doit pas dupliquer une récompense ni remettre un relais déjà reconnu dans un état incompatible.

## 10. Priorités de production et recette

| Priorité | Travail de conception | Preuve attendue |
|---|---|---|
| P0 | Conserver une descente terminable et ses cinq conclusions | Parcours complets avec conditions expliquées |
| P0 | Maintenir génération, reprises et objectifs cohérents | Graines rejouées et checkpoint restauré |
| P1 | Approfondir les différences de zones | Choix de routes et menaces reconnaissables |
| P1 | Affiner l’information sonore et visuelle | Joueur capable d’expliquer une détection |
| P2 | Ajouter des variantes après validation du socle | Nouvelle variante qui change une décision |

L’audit documentaire ne constitue pas un nouveau playtest. Le README référence les contrôles de génération, connectivité, pathfinding, fins et sauvegardes ; les essais visuels et tactiles restent à exécuter pour toute modification de comportement.

## Sources

- **[S1]** [README du projet](https://github.com/darknigthmare/backrooms-liminal-escape/blob/main/README.md), lu le 13 décembre 2026.
- **[S2]** [Provenance des assets](https://github.com/darknigthmare/backrooms-liminal-escape/blob/main/assets/README.md).
