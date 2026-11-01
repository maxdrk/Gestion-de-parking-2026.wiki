# Diagramme et fiche use case

## Diagramme use case

<img width="627" height="622" alt="DIAGRAM USE CASE PARKING" src="https://github.com/user-attachments/assets/17515c7a-ebc1-4996-8edf-0dc3ee133973" />

## Fiches use case

### Fiche Use Case F-01 : Entrée du parking (Maxime Derick)

| Rubrique | Contenu |
|---|---|
| Identifiant | F-01 |
| Nom | Entrer dans le parking |
| Auteur | Maxime Derick |
| Acteur principal | Client |
| Objectif | Permettre au client d'accéder au parking et de générer un ticket de stationnement. |
| Déclencheur | Le client se présente devant la borne d'entrée du parking. |
| Préconditions | - Le client se présente avec son véhicule devant la borne.<br>- Au moins une place de stationnement est disponible. |
| Postconditions (succès) | - Un ticket unique est généré.<br>- Le ticket est enregistré dans la base de données avec son heure d'entrée.<br> - La plaque est enregistré dans la base de données<br>- La barrière d'entrée s'ouvre. |
| Postconditions (échec) | - Aucun ticket n'est généré.<br>- La barrière reste fermée.<br>- L'incident est signalé afin de permettre une intervention. |
| Cas liés | F-06 Gérer les abonnés ; F-07 Superviser le parking ; F-09 Tracer les incidents. |

#### Scénario nominal

| Étape | Action |
|---|---|
| 1 | Le client appuie sur le bouton de génération d'un ticket. |
| 2 | Le système vérifie la disponibilité des places. |
| 3 | Le système génère un ticket avec un identifiant unique et enregistre l'heure d'entrée. La plaque est également enregistré dans la base de données en cas de perte de ticket. |
| 4 | Le système commande l'ouverture de la barrière. |
| 5 | Le client récupère son ticket et entre dans le parking. |

#### Scénarios alternatifs

##### A1 : Gestion des abonnés

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | L'abonné présente son badge devant le lecteur. | Le système identifie le badge et vérifie sa validité. |
| 2 | / | Le système vérifie la formule d'abonnement associée au badge. |
| 3 | / | Si l'abonnement est permanent, l'accès est autorisé sans restriction horaire ni limite de durée. |
| 4 | / | Si l'abonnement est jour, le système vérifie que l'accès a lieu du lundi au vendredi, entre 7 h et 19 h. |
| 5 | / | Si les conditions d'accès sont respectées, l'entrée est enregistrée et la barrière s'ouvre. |
| 6 | / | Si l'abonné jour se présente en dehors de sa plage horaire, le système applique les conditions de tarification normale. |

##### A2 : Badge expiré ou invalide

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | L'abonné présente son badge. | Le système détecte que le badge est expiré ou invalide. |
| 2 | / | Le système refuse l'accès par abonnement et informe le client. |
| 3 | Le client appuie sur le bouton de génération d'un ticket. | Le système reprend le scénario nominal d'un client classique. |

##### A3 : Parking complet

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | Le client demande l'accès au parking. | Le système constate que les 220 places sont occupées. |
| 2 | / | Le système informe le client que le parking est complet. |
| 3 | / | La barrière reste fermée. |

##### A4 : Problème technique

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | Le client tente d'obtenir un ticket ou de présenter son badge. | Le système détecte une anomalie empêchant le traitement de la demande. |
| 2 | Le client contacte l'agent d'accueil ou utilise l'interphone. | L'incident est signalé pour permettre une intervention. |
| 3 | L'agent intervient si nécessaire. | L'accès est autorisé uniquement après résolution du problème et vérification des conditions d'accès. |


### Justification fiche use case F-01

L'entrée du parking constitue un point essentiel du fonctionnement du système. Elle représente le premier contact entre l'utilisateur et le parking et permet d'initier une session de stationnement.

Ce cas d'utilisation est indispensable puisqu'il permet de gérer l'accès des clients occasionnels et des abonnés, de vérifier leurs droits d'accès et d'enregistrer chaque entrée. Sans ce processus, le système ne pourrait pas assurer le suivi des véhicules, la gestion des stationnements ni la facturation des clients.


---
### Fiche Use Case F-02 : Sortie du parking (Liam Bruyere)

#### 1. Informations générales

| Rubrique | Contenu |
|---|---|
| Identifiant | F-02 |
| Nom | Sortie du parking |
| Auteur | Liam Bruyere|
| Acteur principal | Client |
| Acteurs secondaires | Agent d'accueil |
| Objectif | Permettre au client de régler son stationnement et de quitter le parking. |
| Déclencheur | Le client se présente devant la borne de paiement ou de sortie avec son ticket. |
| Préconditions | - Le client possède un ticket de stationnement valide.<br>- Une entrée correspondant au ticket est enregistrée dans le système. |
| Postconditions (succès) | - Le paiement du stationnement est enregistré.<br>- La sortie du véhicule est enregistrée dans la base de données.<br>- La barrière de sortie s'ouvre. |
| Postconditions (échec) | - La barrière reste fermée.<br>- Le paiement ou la sortie n'est pas validé.<br>- Un incident peut être signalé à l'agent d'accueil ou via l'interphone. |
| Cas liés | F-01 Entrée du parking ; F-07 Superviser le parking ; F-09 Tracer les incidents. |

#### 2. Scénario nominal : Paiement et sortie

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | Le client se présente à la borne de paiement et insère son ticket. | Le système lit l'identifiant du ticket. |
| 2 | / | Le système récupère l'heure d'entrée et calcule la durée du stationnement. |
| 3 | / | Le système calcule le montant à payer selon la grille tarifaire en vigueur. |
| 4 | Le client effectue le paiement. | Le système valide et enregistre le paiement. |
| 5 | Le client se présente à la borne de sortie et insère son ticket payé. | Le système vérifie que le paiement a été effectué et que le délai de sortie de 15 minutes n'est pas dépassé. |
| 6 | / | Le système autorise l'ouverture de la barrière. |
| 7 | Le client quitte le parking. | Le système enregistre l'heure de sortie et libère une place de stationnement. |

#### 3. Scénarios alternatifs

##### A1 : Dépassement du délai de sortie

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | Le client présente son ticket payé à la borne de sortie. | Le système constate que le délai de 15 minutes est dépassé. |
| 2 | / | Le système refuse l'ouverture de la barrière et informe le client. |
| 3 | Le client effectue un paiement complémentaire. | Le système calcule le supplément depuis l'heure du paiement précédent, sans appliquer les 30 minutes gratuites. |
| 4 | / | Le système valide le paiement complémentaire et autorise la sortie. |

##### A2 : Ticket perdu

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | Le client signale la perte de son ticket à l'agent d'accueil ou via l'interphone. | Le système permet à l'agent de rechercher le véhicule à partir de sa plaque d'immatriculation. |
| 2 | / | Si l'heure d'entrée est retrouvée grâce à la plaque enregistrée par la caméra, le système calcule le tarif normal. |
| 3 | / | Si l'heure d'entrée ne peut pas être retrouvée, un forfait de 25 € est appliqué. |
| 4 | Le client effectue le paiement. | Le système enregistre le paiement et permet la sortie du véhicule. |

##### A3 : Paiement refusé

| Étape | Action de l'acteur | Réaction du système |
|---|---|---|
| 1 | Le client tente d'effectuer le paiement. | Le système détecte que la transaction est refusée. |
| 2 | / | Le système informe le client que le paiement n'a pas été validé. |
| 3 | Le client tente un autre moyen de paiement ou contacte l'agent. | Le système attend la validation du paiement avant d'autoriser la sortie. |

#### 4. Règles métier associées

| Référence | Description |
|---|---|
| RM-05 à RM-08 | Tarification horaire, tarif de nuit et plafond de 12 € par période de 24 heures. |
| RM-09 | Gestion des tickets perdus et application du forfait de 25 € si l'heure d'entrée ne peut pas être retrouvée. |
| RM-10 | Le client dispose de 15 minutes après le paiement pour quitter le parking. |
| RM-11 | Au-delà du délai de sortie, un supplément est calculé depuis l'heure du paiement précédent, sans les 30 minutes gratuites. |

### Justification fiche use case F-02 

la sortie du parking est l'étape qui clôture le passage d'un usager dans le parking. C'est à ce moment que le que le système vérifie que le client horaire a bien payé son stationnement, ou que l'abonné dispose d'un badge valide, avant d'ouvrir la barrière.

Ce cas d'utilisation est donc essentiel pour garantir que chaque stationnement est payé et que le même ticket ne peut pas servir deux fois. il permet aussi d'enregistrer chaque sortie et de libérer de la place.

 Sans se processus, le système ne pourra ni encaisser correctement les clients ni connaître le nombre réel de places disponibles 

---

### Fiche Use Case F-07 : Superviser le parking (Gregory Kabasele)

| Rubrique                | Contenu                                                                                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Identifiant             | F-07                                                                                                                                       |
| Nom                     | Superviser le parking                                                                                                                      |
| Auteur                  | Gregory Kabasele                                                                                                                           |
| Acteur principal        | Agent d'accueil, directeur                                                                                                                 |
| Objectif                | Suivre depuis le guichet l'activité du parking : occupation, passages, paiements, véhicules présents et incidents.                         |
| Déclencheur             | L'agent ou le directeur ouvre l'écran de supervision.                                                                                      |
| Préconditions           | - L'utilisateur est sur place, au guichet.<br>- L'utilisateur est connecté au système.                                                     |
| Postconditions (succès) | - Les informations demandées sont affichées.<br>- En cas de correction, le nombre de places occupées est mis à jour avec sa justification. |
| Postconditions (échec)  | - Aucune donnée n'est modifiée.                                                                                                            |
| Cas liés                | F-01 Entrer dans le parking ; F-02 Sortir du parking ; F-08 Clôturer la caisse ; F-09 Tracer les incidents.                                |

#### Scénario nominal

|Étape|Action|
|---|---|
|1|L'utilisateur ouvre la supervision.|
|2|Le système affiche le nombre de places occupées et libres, séparément pour les places publiques et les places abonnés.|
|3|Le système affiche la liste des véhicules présents dans le parking.|
|4|Le système affiche les incidents non résolus.|
|5|L'utilisateur choisit une journée.|
|6|Le système affiche les passages de cette journée avec l'heure, le sens, la plaque, et le ticket ou le badge.|
|7|Le système affiche les paiements de cette journée avec le montant, le mode et le lieu d'encaissement.|

#### Scénarios alternatifs

##### A1 : Correction du nombre de places occupées

|Étape|Action de l'acteur|Réaction du système|
|---|---|---|
|1|L'agent constate un écart entre le compteur et la réalité.|/|
|2|L'agent saisit le nombre corrigé et une justification.|Le système vérifie qu'une justification est présente.|
|3|/|Le système enregistre la correction et met à jour l'affichage.|

##### A2 : Correction sans justification

|Étape|Action de l'acteur|Réaction du système|
|---|---|---|
|1|L'agent valide une correction sans justification.|Le système refuse la correction.|
|2|L'agent saisit une justification.|Le système reprend à l'étape 3 de A1.|

##### A3 : Sortie d'un véhicule

|Étape|Action de l'acteur|Réaction du système|
|---|---|---|
|1|Un véhicule présent sort du parking.|Le système retire le véhicule de la liste des véhicules présents.|

##### A4 : Résolution d'un incident

|Étape|Action de l'acteur|Réaction du système|
|---|---|---|
|1|L'agent marque un incident comme résolu (F-09).|Le système retire l'incident de la liste des incidents non résolus.|
|2|/|L'incident reste visible dans l'historique.|

##### A5 : Aucune activité pour la journée choisie

|Étape|Action de l'acteur|Réaction du système|
|---|---|---|
|1|L'utilisateur choisit une journée sans passage ni paiement.|Le système affiche une liste vide.|

#### Justification de la fiche use case F-07

La supervision est la fonctionnalité qui rassemble toutes les autres. Elle affiche les entrées et les sorties, les paiements à la caisse automatique et la clôture de caisse et la gestion des incidents. La détailler oblige donc à vérifier que les données des autres fonctionnalités sont cohérentes et suffisantes. C'est aussi l'outil principal du directeur et de l'agent pour suivre le parking au quotidien, ce qui signifie donc qu'elle est indispensable.

