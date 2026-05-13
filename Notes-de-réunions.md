# 12/05/2026
Lors de cette réunion, nous avons présenté les différentes tâches réalisées pendant le sprint 6.

# 04/05/2026
Lors de cette réunion, le client a présenté les adaptations visuelles souhaitées. Nous avons également recensé les problèmes rencontrés durant la phase de test client. L’ensemble de ces éléments a ensuite été priorisé et consigné dans le backlog.

# 15/04/2026
Objectif du Sprint n°6 : Adaptations visuelles et déploiement

### Textes manquants :
* Textes de fin de partie, selon qu’elle soit réussie, abandonnée ou qu’aucune espèce n’ait été découverte.
* Texte de présentation de la phase décollage

### Prochaines réunions :
* 4/05/2026 à 14h : Sprint planning en présentiel
* 12/05/2026 à 11h30 : Sprint review

# 02/04/2026
Objectif du Sprint n°5 : Mettre en place la phase des espèces

### Modifications à apporter sur le Sprint n°4
* Déplacer le formulaire des ressources pour les demander après la phase décollage

# 18/03/2026
Objectif du Sprint n°4 : Mettre en place la phase de décollage et améliorer la qualité globale du projet

### Modifications à apporter sur le Sprint n°3
* Ajustements de certains textes

### Éléments de réponse pour le Sprint n°4
* Lors de la phase de décollage, un vaisseau progresse le long de la trajectoire en passant d’une étape à l’autre. À chaque étape, une description précise l’objectif, tandis que les missions bonus ou les symboles à collecter sont affichés et peuvent être validés une fois obtenus, permettant ainsi de passer à l’étape suivante.
* L’encodage des ressources s’effectue à la fin de la phase de décollage, et non entre chaque étape de vol.
* Lorsqu’une équipe n’a plus de ressources, la fin de partie est déclenchée directement, sans passer par la phase de décollage.
* Ajout de statistiques globales (nombre de parties effectuées par mois et par an).

### Remarque
* Un test en conditions réelles est prévu le 31/03, de 9h30 à 12h30.

# 06/03/2026
Objectif du Sprint n°3 : Finalisation de la partie mission et amélioration global du site

### Modifications à apporter sur le Sprint n°2
* Si le temps le permet, mieux intégrer l'aide concernant les technologies d'IA
* Page mission côté élèves :
    * Il doit être possible de commencer plusieurs projets en même temps, sans devoir les terminer dans un ordre précis
    * Afficher un badge "check" afin de différencier les missions disponibles des missions validées
    * Lorsqu'une équipe invalide une mission, toute la suite du projet doit également être invalidée
* Revoir le dashboard côté professeur afin que la barre de progression reste de taille fixe et remplacer le pourcentage par le nombre de missions réalisées sur le nombre total de missions
* Lorsqu'une équipe valide une mission bonus, une popup accompagnée d’un son s’affiche sur le dashboard, avec le badge de l’équipe et le nom de la mission.

### Éléments de réponse pour le Sprint n°3
* Pour l'affichage des missions de chaque équipe sur le dashboard du professeur, nous utiliserons des onglets contenant le badge des équipes. Chaque onglet affichera les missions de l’équipe correspondante.
* Lorsque la partie commence, une présentation textuelle s'affiche sur l'écran du professeur, ainsi qu'une présentation de l'équipe sur chaque appareil des élèves.
* Lorsque toutes les équipes ont terminé leurs missions, le professeur aura la possibilité de démarrer la phase de décollage via un bouton. Cela affichera alors un formulaire permettant aux élèves d’encoder leurs ressources.

### Remarque
Le design du site sera retravaillé lors des derniers sprints.

# 18/02/2026
Objectif du Sprint n°2 : Gestion des missions (côté professeur et côté élèves)

### Modifications à apporter sur le Sprint n°1
Le style des différents écrans sera revu lors de prochains sprints, lorsque nous aurons accès aux éléments visuels des maquettes. 
Sur la page d'affichage du code de la partie, les badges des équipes devront apparaitre grisés par défaut, puis s'afficher en couleur une fois l'équipe connectée à la partie.

### Eléments de réponse pour le Sprint n°2
* Les maquettes et les textes ont été transmis par mail et ajoutés au wiki
* L'écran "Mission" comprend une boite à outils avec les boutons suivants : Etat des missions, Fin de tour, Aide IA et Tutoriels (réservé aux professeurs)
* Chaque équipe dispose de 7 missions et de 2 missions bonus, à l'exception de l'équipe MECA qui dispose de 8 missions
* La saisie des ressources n'est requise qu'à la fin de la phase mission
* Sur le dashboard professeur, une barre de progression des missions est affichée. Pour les équipes ayant terminées leurs missions, cette barre est remplacée par l'affichage du nombre d'énergies restantes

### Remarques
Afin d'obtenir davantage de retours, un message sera envoyé sur Teams pour informer qu'une nouvelle fonctionnalité a été déployé sur le serveur de test : https://test-revise.org 

# 3/02/2026

### Organisation et communication
* Les dates des Sprint Review et Sprint Planning ont été définies (cf. réunions planifiées dans Teams).
* Les canaux de communication retenus sont :
    * Teams pour les échanges courants
    * Mails ou liens SwissTransfer pour le partage de fichiers

### Fonctionnalités détaillées
1. Phase d'introduction
* Le prof peut choisir le nombre d'équipes (4 ou 6)
* Les élèves peuvent rejoindre la partie grâce à un code affiché par le prof et sélectionner leur équipe (1 appareil par équipe)
* Le prof peut afficher la présentation du jeu sous forme textuelle et/ou sous forme de capsules audio
* Chaque équipe a accès à la présentation de son équipe en version textuelle et/ou audio

2. Phase Mission
* Chaque élève peut indiquer la réalisation d'une mission (normale ou bonus)
* À la fin de chaque mission, une checklist est disponible afin de vérifier que toutes les étapes ont été réalisées
* Un symbole d'aide permet d'afficher une aide sous forme d'image pour expliquer les étapes de la checklist
* Une aide est également disponible pour expliquer les différentes technologies
* Le prof dispose d'une barre de progression par équipe, représentée par le logo de celle-ci et d'un tableau de suivi lui donnant accès à l'ensemble des informations visibles par les équipes

3. Phase Décollage
* Chaque équipe encode ses ressources restantes
* Les énergies restantes par équipe sont affichées sur le board du prof
* La trajectoire du vaisseau est affichée sur le board du prof
* Le vaisseau suit dynamiquement la trajectoire et s'arrête à chaque étape avec une explication textuelle associée
* Les bonus nécessaires sont automatiquement affichés s'ils ont été gagné, à défaut les éléments requis pour passer à l'étape suivante sont indiqués
* Le passage à l'étape suivante est déclenché par une action du prof via un bouton

4. Phase Espèce
* Les équipes encodent leurs ressources restantes
* Une jauge se remplit en fonction des ressources, elle affiche les espèces découvertes et chaque espèce est accompagnée d'une explication

5. Phase de fin
* Une animation textuelle et/ou audio de fin de partie est disponible

NB : Les animations de début et de fin de partie sont sélectionnables par le prof via un menu