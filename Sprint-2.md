*Date* : 19/2 → 4/3

# Sprint Planning

*Sprint Goal* : Mise en place des écrans de partie (prof et élève), permettant de remplir les missions effectuées

*Capacité de l'équipe* : totale

# Daily

## 19/2

- [All] Sprint planning

## 20/2
- [Hugo] Gestion des parties fantome + amélioration des tests unitaires
- [Simon] Affichage des missions (arborescence)
- [Erin] Réalisation de la boîte à outils pour les profs et élèves
- [Mallory] Refactor de la gestion des missions + review

## 21/2
- [Hugo] Lobby par défaut pour le testing + exposer endpoint pour info lobby
- [Simon] Suite affichage des missions (arborescence) + affichage de la checklist
- [Mallory] Ajout de tests unitaires + review

## 22/2
- [Simon] Suite et fin affichage des missions (arborescence)
- [Erin] Code review
- [Taj] debut de l'Us 53 affichage des progression + logo coté prof
- [Mallory] Gestion des erreurs (backend) + review

## 23/2
- [Hugo] Code Review
- [Erin] Boîte à outils (fin) + Affichage des descriptions des technologies IA
- [Simon] peaufinage du design de l'affichage des missions (arborescence)
- [Mallory] Tests unitaires pour la gestion des erreurs
- [Taj] suite de l'us 53 

## 24/2
- [Taj] Suite de l'affichage des progressions logo-équipe et badges 
- [Mallory] Changement du workflow de Sonar pour Dependabot

## 25/2
- [Simon] Test frontend 
- [Mallory] Création d'une version de la boîte à outil épurée
- [Erin] Gestion des erreurs renvoyées par le back : mise en place du dictionnaire côté front

## 26/2
- [Simon] Action sur les boutons mission (valider/invalider)
- [Erin] Gestion des erreurs renvoyées par le back : affichage des erreurs à l'utilisateur

## 27/2
- [Hugo] Etat mission + review
- [Mallory] Adaptation de la nouvelle boîte à outil pour le texte multiligne
- [Erin] Code review
- [Simon] Validation et invalidation des missions
- [Taj] Suite de l'affichage des progressions logo-équipe et badges 

## 28/2
- [Simon] Validation et invalidation des missions (suite)

## 01/3
- [Simon] Validation et invalidation des missions (amélioration) et refresh page mission
- [Erin] Correction des issues SonarQube + Amélioration de la checklist selon les retours client
- [Taj] Suite de l'us 53 correction des erreurs

## 02/3
- [Mallory] Nettoyage du repo front (dependabot, branch, ...) + Review + Correction CORS
- [Hugo] Review de code + test + correction PR
- [Erin] Code review
- [Taj] review 
- [Simon] Validation et invalidation des missions (correction review) et refresh page mission (fin et correction review)

## 04/3
- [Hugo] Review + déploiement
- [Taj] Review + correction des erreurs + deploiement 
- [Erin] Code review

## Burnup chart final :
<img width="985" height="432" alt="Screenshot 2026-03-04 at 21 02 06" src="https://github.com/user-attachments/assets/1b3dba82-fedb-4a91-b7eb-2faffe00627a" />

Remarques :

- Les pointes de développement correspondent au weekend, moment où l'équipe de développement à plus de temps.
- Les phases de stagnation correspondent aux jours de cours, moment où moins de temps est disponible pour développer.

# Sprint Review

## Fonctionnalités présentées :

- Page boite à outils étudiants et professeur [OK]
- Page validation mission [OK modulo modifications]
- Page aide IA [OK]
- Page progression équipe [OK modulo modifications]

## Feedback reçu :

- Le design final et les interactions utilisateurs seront à préciser dans les derniers sprints, le focus est sur les fonctionnalités
- Le designer doit revenir vers nous avec des resources plus précises dans les prochaines semaines
- Bonne progression sur le projet

# Sprint Retrospective

## Ce qui s'est bien passé (keep) : 

- Sprint objectif rempli
- Amélioration sur la répartition et la dépendance des tâches
- Plus de temps a été mis sur le sprint planning et la compréhension des tâches, ce qui a permet d'avancer plus facilement et de mieux définir les tâches
- Le testing de l'application a été rendu plus facile
- La documentation aide à mieux comprendre les interactions entre le front et back

## Ce qui a posé problème : 

- Le testing est toujours contraignant (besoin de 4 navigateurs), ça devrait être facilité dans le prochain sprint en passant des cookies aux sessions
- PR acceptées qui n'étaient pas merge
- Beaucoup de branches non supprimées alors que les PR étaient merge
- Incertitude quant aux rendus et aux comportements des tâches

## Actions d'amélioration pour le prochain sprint : 

- Politique de branching plus claire : une fois qu'une PR est approuvée, le créateur doit la merge
- Politique de branching plus claire : une fois qu'une PR est merge, le créateur doit supprimer la branche
- Poser des questions aux clients et lui demander de bien définir la tâche

# Ressenti sur le Sprint : 

- Hugo : 7/10
- Mallory : 8/10
- Erin : 8/10
- Simon : 8/10
- Taj : 7/10

