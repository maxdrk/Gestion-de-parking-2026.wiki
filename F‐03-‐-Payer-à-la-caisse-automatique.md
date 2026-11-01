### Fiche Use Case F-03 : Payer à la caisse automatique (Vlad Volodichev)

| Rubrique | Contenu |
| --- | --- |
| Identifiant | F-03 |
| Nom | Payer à la caisse automatique |
| Auteur | Vlad Volodichev |
| Acteur principal | Client |
| Acteurs secondaires | Agent d'accueil, en cas de problème nécessitant une intervention. |
| Objectif | Permettre au client de connaître le montant dû, de régler son stationnement et de disposer d'un ticket acquitté pour se présenter à la sortie. |
| Déclencheur | Le client présente son ticket à la caisse automatique. |
| Préconditions | Le client dispose d'un ticket correspondant à une entrée enregistrée et à un stationnement en cours. La caisse automatique est disponible. |
| Postconditions (succès) | Le ticket est marqué comme acquitté. Le montant et la date et l'heure du paiement sont enregistrés et associés au ticket. Le client dispose du délai de sortie de 15 minutes prévu dans F-02. |
| Postconditions (échec) | Aucun paiement réussi n'est validé par cette tentative. Le ticket conserve son état antérieur tant que le résultat du paiement n'est pas confirmé et enregistré. Le client est informé du problème ; une intervention peut être demandée. |
| Cas liés | F-01 Entrer dans le parking ; F-02 Sortir du parking ; F-07 Superviser le parking ; F-09 Tracer les incidents. |

#### Scénario nominal

| Étape | Action de l'acteur | Réaction du système |
| --- | --- | --- |
| 1 | Le client présente son ticket à la caisse automatique. | Le système lit l'identifiant du ticket. |
| 2 | / | Le système recherche le ticket, récupère l'heure d'entrée et vérifie que le stationnement est en cours et que le ticket n'est pas déjà acquitté. |
| 3 | / | Le système calcule la durée écoulée depuis l'entrée jusqu'à l'instant du calcul, applique la grille tarifaire et affiche le montant à payer. |
| 4 | Le client consulte le montant et poursuit l'opération. | Le système invite le client à effectuer le paiement selon les moyens prévus par le projet. |
| 5 | Le client effectue le paiement. | Le système reçoit la confirmation de réussite du paiement. |
| 6 | / | Le système enregistre le montant, la date et l'heure du paiement et marque le ticket comme acquitté. |
| 7 | Le client termine l'opération et se dirige vers la sortie. | Le système affiche la confirmation et indique le délai de sortie de 15 minutes. La vérification du ticket à la sortie relève de F-02. |

#### Scénarios alternatifs

##### A1 : Ticket non reconnu ou stationnement déjà terminé

| Étape | Action de l'acteur | Réaction du système |
| --- | --- | --- |
| 1 | Le client présente son ticket. | Le système ne retrouve pas le ticket ou constate que le stationnement correspondant est déjà terminé. |
| 2 | / | Le système affiche un message et ne lance pas le paiement. |
| 3 | Le client présente un autre ticket ou demande de l'aide. | Le système traite la nouvelle demande ou permet de solliciter l'agent d'accueil. |

##### A2 : Ticket déjà acquitté

| Étape | Action de l'acteur | Réaction du système |
| --- | --- | --- |
| 1 | Le client présente un ticket déjà acquitté. | Le système retrouve le paiement enregistré. |
| 2 | / | Le système informe le client et ne réalise pas une deuxième fois le même paiement. |
| 3 | / | Si le délai de sortie est encore valable, le système invite le client à rejoindre la sortie. Sinon, le traitement prévu pour le dépassement du délai dans F-02 s'applique. |

##### A3 : Stationnement gratuit

| Étape | Action de l'acteur | Réaction du système |
| --- | --- | --- |
| 1 | Le client présente son ticket. | Le système calcule un montant nul, notamment lorsque la durée ne dépasse pas les 30 premières minutes gratuites. |
| 2 | / | Le système informe le client qu'aucun règlement n'est nécessaire. |
| 3 | Le client termine l'opération. | Le système enregistre la validation gratuite avec un montant nul et un horodatage, puis indique au client de se présenter à la sortie. |

##### A4 : Paiement refusé ou opération annulée

| Étape | Action de l'acteur | Réaction du système |
| --- | --- | --- |
| 1 | Le client tente de payer ou annule avant la confirmation du paiement. | Le système reçoit un refus ou prend en compte l'annulation. |
| 2 | / | Le système informe le client et ne marque pas le ticket comme acquitté. |
| 3 | Le client choisit de réessayer ou d'arrêter. | Si aucun paiement n'a été confirmé, le système permet une nouvelle tentative ou termine l'opération. |

##### A5 : Problème technique

| Étape | Action de l'acteur | Réaction du système |
| --- | --- | --- |
| 1 | Le client utilise la caisse automatique. | Le système détecte une anomalie empêchant de terminer correctement l'opération. |
| 2 | / | Le système signale le problème et n'affiche pas de confirmation de succès sans enregistrement du paiement. |
| 3 | Le client contacte l'agent d'accueil ou utilise l'interphone. | L'incident est signalé pour intervention. Si le résultat d'un paiement est incertain, il est vérifié avant toute nouvelle tentative afin d'éviter un double paiement. |

#### Règles métier associées

| Référence | Règle |
| --- | --- |
| R1 | Les 30 premières minutes de stationnement sont gratuites. Cette période gratuite est accordée une seule fois par stationnement. |
| R2 | De 7 h à 19 h, chaque quart d'heure commencé après la période gratuite est facturé 0,30 €. |
| R3 | De 19 h à 7 h, un forfait de nuit de 3 € s'applique. |
| R4 | Le montant est plafonné à 12 € par période de 24 heures calculée à partir de l'heure d'entrée. |
| R5 | Le montant présenté à la caisse est calculé avant le départ effectif du véhicule. L'heure réelle de sortie est enregistrée dans F-02. |
| R6 | Après le paiement, le client dispose de 15 minutes pour se présenter à la sortie, conformément au scénario F-02 fourni. |
| R7 | Le calcul ou l'affichage du montant ne suffit pas à rendre le ticket acquitté : une confirmation et un enregistrement sont nécessaires. |

#### Justification de la fiche Use Case F-03

Le paiement à la caisse automatique constitue une étape essentielle du parcours d'un client occasionnel : entrer dans le parking, payer son stationnement, puis sortir. Ce cas d'utilisation permet d'appliquer les règles tarifaires et de conserver une trace du règlement associé au ticket.

Nous avons choisi cette fonctionnalité parce qu'elle relie le calcul du montant dû à la validation utilisée lors de la sortie. Elle permet également de décrire des situations importantes pour le fonctionnement du système, telles qu'un ticket non reconnu, un stationnement gratuit, un paiement refusé ou une tentative de paiement d'un ticket déjà acquitté.
