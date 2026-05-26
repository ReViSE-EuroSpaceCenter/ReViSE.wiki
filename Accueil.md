# Bienvenue dans le wiki du projet ReVisE !

## Architecture


ReVisE repose sur une architecture **client-serveur** (représentée par l'image ci-dessous), pensée pour garantir une communication fluide et une synchronisation en temps réel entre les différentes équipes participant à une même partie.

<img width="1048" height="250" alt="WebServeur" src="https://github.com/user-attachments/assets/e33063c1-0b89-46a8-b81a-8b272726a102" />

Le **frontend** correspond à l’interface utilisée par chaque équipe. Chaque session de jeu fonctionne comme un client indépendant connecté au serveur central.

Le **backend** centralise la logique métier : gestion des parties, synchronisation de l’état du jeu entre les participants, et isolation stricte des différentes sessions afin de garantir sécurité et cohérence.

La communication entre le frontend et le backend repose sur deux mécanismes complémentaires :

- **WebSockets** pour les échanges en temps réel : progression du jeu, mises à jour d’état et synchronisation instantanée ;
- **API REST** pour les actions ponctuelles comme créer ou rejoindre une partie.

Enfin, aucune **base de données persistante** n’est actuellement nécessaire. L’application stocke volontairement un minimum d’informations, uniquement pendant la durée d’une session, afin de respecter la confidentialité des utilisateurs.

---

## Choix technologiques

### Frontend — Next.js (TypeScript)

Le frontend a été développé avec **Next.js** et **TypeScript** afin de bénéficier d’un environnement moderne, performant et adapté au développement d’interfaces web dynamiques.

Ce choix apporte plusieurs avantages :

- **Structure claire et maintenable** grâce au typage statique de TypeScript ;
- **Excellente expérience de développement** avec routing intégré, composants réutilisables et hot reload ;
- **Bonnes performances** grâce aux optimisations natives de Next.js.

### Backend — Spring Boot (Java)

Le backend repose sur **Spring Boot**. Ce choix répond à une double motivation : utiliser une technologie robuste pour gérer la logique serveur, tout en explorant un framework que nous n’avions pas encore eu l’occasion d’utiliser.

Bien que d’autres solutions comme **.NET** ou **FastAPI** aient été envisagées, Spring Boot s’est imposé grâce à :

- **Sa robustesse et sa fiabilité** pour le développement d’API REST ;
- **Son architecture claire et scalable**, adaptée à un projet évolutif ;
- **Son écosystème complet**, notamment pour la sécurité et les tests ;
- **Sa forte adoption en entreprise**, qui en fait une technologie pertinente à maîtriser.

--- 

## Interactions

L'image ci-dessous décrit une interaction avec l'application : les utilisateurs (l'animateur ou une équipe) vont effectuer une action directe (flèche pleine) sur l'application, validation d'une mission, encodage de ressources, ..., qui va provoquer l’envoi d’un événement WebSocket (flèche pointillée) afin de permettre la synchronisation des clients en temps réel.

<img width="948" height="686" alt="Serveur" src="https://github.com/user-attachments/assets/a76a0495-c7d7-430c-abae-805349c0ef57" />

