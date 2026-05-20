## Swagger API

Un Swagger décrit toutes les routes de l'API (requêtes + réponses) et peut-être trouver dans le repo du backend (plus d'infos dans le [readme](https://github.com/ReViSE-EuroSpaceCenter/ReViSE-backend/blob/main/README.md))

## Données par défaut 

Deux lobby sont présents par défaut dans l'application afin de faciliter le testing de l'interface (uniquement disponible en local avec le profile `dev` activé dans le backend).

### Informations sur les lobbies

|             | Equipe 4 joueurs                     | Equipe 6 joueurs                    |
| ----------- | ------------------------------------ | ----------------------------------- |
| Lobby code  | AAAAAA                               | BBBBBB                              |
| Host id     | 12345678-1234-1234-1234-4444444444f1 | 2345678-1234-1234-1234-6666666666f1 |


### Informations sur les clients

| Team Label  | Client id.                           |
| ----------- | ------------------------------------ |
| AERO        | 12345678-1234-1234-1234-0000000000c1 |
| EXPE        | 12345678-1234-1234-1234-0000000000c2 |
| GECO        | 12345678-1234-1234-1234-0000000000c3 |
| MECA        | 12345678-1234-1234-1234-0000000000c4 |
| COOP        | 12345678-1234-1234-1234-0000000000c5 |
| MEDI        | 12345678-1234-1234-1234-0000000000c6 |

Attention, les équipes `GECO` et `MEDI` ne sont disponible que dans le lobby à 6 équipes.

### Exemple de routes 

Pour l'host, accédez au lobby via : https://test-revise.org/teacher/game/{lobby code}

Pour les clients, accédez au lobby via : https://test-revise.org/student/game/{lobby code}/{ team label}


## Rejoindre un lobby (Diagramme de séquence)

<img width="462" height="491" alt="joinLobbySeq drawio" src="https://github.com/user-attachments/assets/ae01c588-d927-48ae-870d-8eecb3c2632f" />

Fichier :
[joinLobbySeq.drawio](https://github.com/user-attachments/files/25287325/joinLobbySeq.drawio)


## Changement de l'état des missions (Diagramme de séquence)

<img width="532" height="611" alt="changeMissionState drawio" src="https://github.com/user-attachments/assets/818405fc-dd01-46d5-9600-0eda9dea1403" />

Fichier : 
[changeMissionState.drawio](https://github.com/user-attachments/files/25927422/changeMissionState.drawio)

## Monitoring

Du monitoring est mis en place via Prometheus pour la collecte de certaines métriques (par exemple le nombre de parties créées) et Grafana pour leur visualisation, offrant une supervision en temps réel des performances et de l’état du système.
