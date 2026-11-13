
## Maxime Derick

### creation_ticket()

Méthode concernant la F-01 : Entrée du parking

#### Signature de la méthode


**def creation_ticket(connection):**


- **Nom :** `creation_ticket`
- **Paramètre :** `connection`
- **Type du paramètre :** `sqlite3.Connection`
- **Type de retour :** `int | None`
- **Description :** Crée un nouveau ticket dans la base de données SQLite et retourne son identifiant unique si l'opération réussit. En cas d'erreur, retourne `None`.

## code repository

- **Repository :** [Lien vers le code](https://github.com/maxdrk/Gestion-de-parking-2026/blob/main/src/tickets/enter.py)
- **Fichier :** `enter.py`
- **Fonction :** `creation_ticket()`
- **Emplacement :** Lignes 4 à 18.

## Tableau des valeurs d'entrée / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `connection` | `sqlite3.Connection` | Connexion active à la base de données SQLite. |
| Sortie | `ticket_id` | `int` | Identifiant unique du ticket créé. |
| Sortie | `None` | `NoneType` | Valeur retournée si une erreur SQLite survient. |

## Spécification PRE / POST

### PRE (Préconditions)

- Une connexion valide à la base de données SQLite doit être fournie.
- La base de données doit être accessible.
- La table `tickets` doit exister.
- La table `tickets` doit permettre l'insertion d'une ligne avec des valeurs par défaut (`DEFAULT VALUES`).

### POST (Postconditions)

**Si l'opération réussit :**
- Un nouveau ticket est créé dans la table `tickets`.
- La transaction est validée avec `commit()`.
- L'identifiant unique du ticket est retourné sous forme d'entier.

**Si une erreur SQLite survient :**
- La transaction est annulée avec `rollback()`. (permettant de revenir à une instance dans la db où tout allait bien)
- Un message d'erreur est affiché.
- La fonction retourne `None`.

---

## Liam Bruyere

Mes trois méthodes concernent la fonctionnalité **F-02 : Sortie du parking**.

### 1. `sortie_ticket`

**Signature**

```python
def sortie_ticket(connection, ticket_id)
```

- `connection` : `sqlite3.Connection`, la connexion à la base `tickets.db`
- `ticket_id` : `int`, le numéro du ticket qui sort
- Retour : `None` (le résultat est enregistré dans la base et affiché à l'écran)

**Code :** [src/tickets/exit.py, lignes 11 à 25](https://github.com/maxdrk/Gestion-de-parking-2026/blob/0f2420cd22ceee8bda1a26e7e408f8e7b6d4e93b/src/tickets/exit.py#L11-L25)

**Tableau des valeurs d'entrée/sortie**

L'appel a lieu le 12/11/2026 à 09:48:54.

| `ticket_id` | État avant (table `tickets`) | Affichage | État après | Retour |
|---|---|---|---|---|
| `1` | ticket 1 : entrée `2026-11-12 09:00:00`, pas de sortie | `Ticket 1 : entrée à 2026-11-12 09:00:00, sortie à 2026-11-12 09:48:54` | sortie du ticket 1 = `2026-11-12 09:48:54` | `None` |
| `1` (2ᵉ appel) | ticket 1 : sortie `2026-11-12 09:48:54` | `Ce ticket a déjà été clôturé.` | inchangé | `None` |
| `2` | ticket 2 : entrée `2026-11-12 08:00:00`, sortie `2026-11-12 10:15:00` | `Ce ticket a déjà été clôturé.` | inchangé | `None` |
| `99` | aucun ticket 99 | `Aucun ticket trouvé pour cet ID.` | inchangé | `None` |

**Spécification**

- **PRE :**
  - `connection` est une connexion SQLite ouverte vers une base qui contient la table `tickets` (colonnes `id`, `heure_entree`, `heure_sortie`).
  - `ticket_id` est un entier.
- **POST :**
  - Si le ticket `ticket_id` existe et n'a pas encore d'heure de sortie, son `heure_sortie` reçoit l'heure locale actuelle au format `AAAA-MM-JJ HH:MM:SS`. La modification est enregistrée (`commit`) et la méthode affiche l'heure d'entrée et l'heure de sortie du ticket.
  - Si aucun ticket ne porte ce numéro, la base n'est pas modifiée et la méthode affiche « Aucun ticket trouvé pour cet ID. ».
  - Si le ticket a déjà une heure de sortie, la base n'est pas modifiée et la méthode affiche « Ce ticket a déjà été clôturé. ».
  - Dans tous les cas, aucune autre ligne de la table n'est modifiée et la méthode renvoie `None`.

> **Remarque :** dans le MVP, la sortie est enregistrée **avant** le paiement : `getTickets` calcule la durée entre l'entrée et la sortie, et refuse un ticket encore ouvert. La vérification du paiement et du délai de 15 minutes décrite dans la fiche F-02 n'est pas encore codée.

---

### 2. `obtenir_ticket`

**Signature**

```python
def obtenir_ticket(connection, ticket_id)
```

- `connection` : `sqlite3.Connection`, la connexion à la base `tickets.db`
- `ticket_id` : `int`, le numéro du ticket recherché
- Retour : `tuple` `(id, heure_entree, heure_sortie)`, ou `None`

**Code :** [src/tickets/exit.py, lignes 5 à 9](https://github.com/maxdrk/Gestion-de-parking-2026/blob/0f2420cd22ceee8bda1a26e7e408f8e7b6d4e93b/src/tickets/exit.py#L5-L9)

**Tableau des valeurs d'entrée/sortie**

| `ticket_id` | État de la table `tickets` | Retour |
|---|---|---|
| `1` | ticket 1 : entrée `2026-11-12 09:00:00`, pas de sortie | `(1, '2026-11-12 09:00:00', None)` |
| `2` | ticket 2 : entrée `2026-11-12 08:00:00`, sortie `2026-11-12 10:15:00` | `(2, '2026-11-12 08:00:00', '2026-11-12 10:15:00')` |
| `99` | aucun ticket 99 | `None` |

**Spécification**

- **PRE :**
  - une connexion SQLite est établie 
- **POST :**
  - Si un ticket porte le numéro `ticket_id`, la méthode renvoie le tuple `(id, heure_entree, heure_sortie)` de ce ticket. `heure_sortie` vaut `None` si le ticket n'est pas encore sorti.
  - Sinon, elle renvoie `None`.
  - La base n'est pas modifiée.

> **Remarque :** si la PRE n'est pas respectée (connexion fermée), `sqlite3` lève une `ProgrammingError`.

---

### 3. `script`

**Signature**

```python
def script()
```

- Aucun paramètre : la méthode utilise la variable `connection` du module (connexion à `tickets.db`) et lit les choix de l'utilisateur au clavier.
- Retour : `None`

**Code :** [src/tickets/main.py, lignes 18 à 36](https://github.com/maxdrk/Gestion-de-parking-2026/blob/0f2420cd22ceee8bda1a26e7e408f8e7b6d4e93b/src/tickets/main.py#L18-L36)

**Tableau des valeurs d'entrée/sortie**

Les entrées sont les saisies au clavier, dans l'ordre.

| Saisies | Effet sur la table `tickets` | Affichage (en plus du menu) | Fin |
|---|---|---|---|
| `0` | aucun | rien | renvoie `None` (retour au menu principal) |
| `1`, puis `0` | un nouveau ticket est créé avec l'heure d'entrée actuelle | `Ticket généré avec succès : 3` | renvoie `None` |
| `2`, `3`, puis `0` (ticket 3 ouvert) | l'heure de sortie du ticket 3 est enregistrée | `Ticket 3 : entrée à …, sortie à …` | renvoie `None` |
| `3`, puis `0` | aucun | le tableau des tickets (référence, arrivée, sortie) | renvoie `None` |
| `7` ou `-1`, puis `0` | aucun | `Erreur : veuillez choisir une proposition valide` | renvoie `None` |
| `abc` | aucun | rien | lève `ValueError` |
| `2`, puis `x` | aucun | rien | lève `ValueError` |

**Spécification**

- **PRE :**
  - La variable `connection` du module est une connexion SQLite ouverte et la table `tickets` existe (c'est le cas après l'import de `tickets/main.py`).
  - Chaque saisie de l'utilisateur est un nombre entier : le choix du menu, puis le numéro du ticket pour le choix 2.
- **POST :**
  - La méthode affiche le menu en boucle jusqu'à ce que l'utilisateur tape `0`, puis elle renvoie `None`.
  - Pour chaque choix : `1` crée un ticket (`creation_ticket`), `2` demande un numéro de ticket et enregistre sa sortie (`sortie_ticket`), `3` affiche la table des tickets (`Formjson.toPandas`). Tout autre entier affiche un message d'erreur et le menu revient.
  - Si une saisie n'est pas un entier, la méthode s'arrête en levant `ValueError`. Dans `src/main.py`, cette erreur est attrapée : le programme affiche « Erreur veuillez choisir une proposition valable » et se termine.

---























## Vlad Volodichev

### 1. `getTickets`

**Description**

Recherche un ticket dans la base de données à partir de son identifiant.
Affiche la durée du stationnement et le montant à payer, puis demande
une confirmation à l’utilisateur. Si l’utilisateur saisit « y »,
le ticket est marqué comme payé dans la base de données.
Aucun paiement réel n’est vérifié.

Actuellement, la fonction calcule elle-même le prix : 30 minutes
gratuites, puis 0,30 € par tranche de 15 minutes commencée,
avec un maximum de 12 € pour tout le séjour.

**Correction prévue**

Le code doit être modifié pour remplacer ce calcul interne par
un appel à `calc_amount(entree, sortie)`. Cette fonction appliquera
les tarifs de jour et de nuit ainsi que le plafond de 12 €
par période de 24 heures.

`getTickets` conservera la recherche du ticket, l’affichage du montant,
la demande de confirmation et la mise à jour du statut de paiement.

La spécification ci-dessous décrit le fonctionnement actuel,
avant cette correction.

**Signature**

```python
def getTickets(connexion, id)
```

- `connexion` : la connexion à la base de données.
- `id` : `int`, le numéro du ticket recherché.
- Retour : `float | int | None`.
  - Le montant calculé si l’utilisateur confirme en saisissant « y ».
  - `None` si le ticket n’existe pas, s’il est encore ouvert
    ou si l’utilisateur ne confirme pas.

**Code :** lien vers la fonction `getTickets` à ajouter.

**Tableau des valeurs d’entrée/sortie**

Les heures indiquées appartiennent à la même journée.
Chaque ligne représente un appel indépendant avec `id = 1`.

| État du ticket avant l’appel | Saisie utilisateur | Retour | État après |
| --- | --- | --- | --- |
| Aucun ticket 1 | Non demandée | `None` | Base inchangée |
| Entrée à 10:00, sortie absente, non payé | Non demandée | `None` | Base inchangée |
| Entrée à 10:00, sortie à 10:30, non payé | `y` | `0.0` | Ticket marqué comme payé, modification enregistrée |
| Entrée à 10:00, sortie à 10:31, non payé | `y` | `0.30` | Ticket marqué comme payé, modification enregistrée |
| Entrée à 10:00, sortie à 10:45, non payé | `y` | `0.30` | Ticket marqué comme payé, modification enregistrée |
| Entrée à 10:00, sortie à 10:46, non payé | `y` | `0.60` | Ticket marqué comme payé, modification enregistrée |
| Entrée à 10:00, sortie à 12:00, non payé | `n` | `None` | Base inchangée |
| Entrée à 07:00, sortie à 19:00, non payé | `y` | `12` | Ticket marqué comme payé, modification enregistrée |
| Entrée à 10:00, sortie à 11:00, déjà payé | `y` | `0.60` | Le ticket reste payé ; la mise à jour est exécutée à nouveau |

**Spécification PRE / POST**

**PRE :**

- Une connexion à la base de données SQLite est établie
  et permet la lecture et la modification des données.
- La table `tickets` existe avec les colonnes `id`,
  `heure_entree`, `heure_sortie` et `paid_ticket`.
- `id` est un entier et correspond au
---

### 2. `calc_amount`

**Description**

Calcule le montant du stationnement à partir des dates et heures
d'entrée et de sortie.

Les 30 premières minutes sont gratuites, une seule fois au début
du séjour. Ensuite, le tarif de jour, entre 07h00 et 19h00,
est de 0,30 € par tranche de 15 minutes commencée.
Le tarif de nuit, entre 19h00 et 07h00, est forfaitaire : 3 €.

Le montant est plafonné à 12 € par période de 24 heures,
comptée à partir de l'heure d'entrée.

**Signature**

```python
def calc_amount(entree, sortie)
```

- `entree` : `datetime`, la date et l'heure d'entrée.
- `sortie` : `datetime`, la date et l'heure de sortie.
- Retour : `float`, le montant du stationnement en euros.
- Exceptions :
  - `TypeError` si un argument n'est pas un objet `datetime` ;
  - `ValueError` si une date possède un fuseau horaire effectif
    ou si la sortie précède l'entrée.

**Code :** [Lien vers la fonction calc_amount](URL_DU_CODE)

**Tableau des valeurs d'entrée/sortie**

Les dates du tableau représentent des objets `datetime`
sans fuseau horaire.

| `entree` | `sortie` | Retour attendu | Explication |
| --- | --- | --- | --- |
| 12/11/2026 10:00 | 12/11/2026 10:00 | `0.0` | Durée nulle |
| 12/11/2026 10:00 | 12/11/2026 10:30 | `0.0` | 30 minutes gratuites |
| 12/11/2026 10:00 | 12/11/2026 10:31 | `0.30` | Une tranche commencée |
| 12/11/2026 10:00 | 12/11/2026 10:45 | `0.30` | Une tranche de 15 minutes |
| 12/11/2026 10:00 | 12/11/2026 10:46 | `0.60` | Deux tranches commencées |
| 12/11/2026 20:00 | 12/11/2026 20:30 | `0.0` | Gratuité applicable aussi la nuit |
| 12/11/2026 20:00 | 12/11/2026 20:31 | `3.0` | Forfait de nuit |
| 12/11/2026 18:00 | 12/11/2026 20:00 | `3.60` | 0,60 € de jour et 3 € de nuit |
| 12/11/2026 07:00 | 13/11/2026 07:00 | `12.0` | Une période plafonnée |
| 12/11/2026 07:00 | 14/11/2026 07:00 | `24.0` | Deux périodes plafonnées |

**Cas d'erreur**

| Arguments | Résultat attendu |
| --- | --- |
| `entree` est une chaîne au lieu d'un objet `datetime` | Exception `TypeError` |
| `sortie` vaut `None` | Exception `TypeError` |
| Une date a un `utcoffset()` différent de `None` | Exception `ValueError` |
| Entrée le 12/11/2026 à 11:00, sortie le même jour à 10:00 | Exception `ValueError` |

**Spécification PRE / POST**

**PRE pour un calcul valide :**

- `entree` et `sortie` sont des objets `datetime`.
- Les deux dates sont locales, sans fuseau horaire :
  leur méthode `utcoffset()` renvoie `None`.
- `sortie` est supérieure ou égale à `entree`.
- Les constantes tarifaires conservent les valeurs prévues :
  30 minutes gratuites, 30 centimes par tranche de jour,
  300 centimes par nuit et 1 200 centimes par période de 24 heures.

**POST, en cas de terminaison normale :**

- La fonction retourne un montant de type `float`, exprimé en euros.
- Le montant est positif ou nul.
- Pour une durée inférieure ou égale à 30 minutes,
  le montant retourné vaut `0.0`.
- Pour une durée supérieure à 30 minutes, seules les périodes
  après les 30 premières minutes sont facturées.
- Chaque tranche de jour commencée est facturée à 0,30 €.
- Chaque nuit atteinte pendant la période facturable entraîne
  un forfait de 3 €, avant application du plafond.
- Le forfait n'est pas facturé une seconde fois pour la même nuit
  lorsque celle-ci traverse une limite de période de 24 heures.
- Chaque période de 24 heures, y compris la dernière période
  incomplète, contribue au maximum pour 12 € au montant total.
- Les objets `entree` et `sortie` ne sont pas modifiés.
- La fonction ne lit ni ne modifie la base de données
  et ne demande aucune saisie utilisateur.

**En cas d'argument invalide :**

- Un type incorrect provoque une `TypeError`.
- Une date avec un fuseau horaire effectif provoque une `ValueError`.
- Une sortie antérieure à l'entrée provoque une `ValueError`.
- Dans ces cas, aucun montant n'est retourné.


Utilisation de l’IA : J’ai utilisé ChatGPT pour m’aider à rédiger et à corriger les spécifications de mes fonctions, ainsi qu’à construire les tableaux d’entrée/sortie, à partir de mon code.


## Gregory Kabasele
### FormatJson()

Méthode concernant la F-07 : Superviser le parking

#### Signature de la méthode

`def FormatJson(connexion):`

- Nom : `FormatJson`
- Paramètre : `connexion`
- Type du paramètre : `sqlite3.Connection`
- Type de retour : `str`
- Description : Lit tous les tickets de la table tickets et les retourne sous forme de texte JSON. Chaque ticket devient un objet avec les clés « référence », « arrivée », « sortie » et « payé ».

#### Code repository

- Repository : [Formjson.py](https://github.com/maxdrk/Gestion-de-parking-2026/blob/MVP/tickets/Formjson.py#L18-L23)
- Fichier : `Formjson.py`
- Fonction : `FormatJson()`
- Emplacement : `Lignes 18 à 23.`

#### Tableau des valeurs d'entrée / sortie

|Type|Nom|Type de données|Description|
|---|---|---|---|
|Entrée|connexion|sqlite3.Connection|Connexion active à la base de données SQLite.|
|Sortie|json|str|Liste JSON des tickets, mise en forme pour être lisible, accents conservés.|
|Sortie|"[]"|str|Valeur retournée si la table tickets est vide.|

#### Spécification PRE / POST

##### PRE (Préconditions)

- Une connexion ouverte à la base de données SQLite doit être fournie.
- La table tickets doit exister avec les colonnes id, heure_entree, heure_sortie et paid_ticket (elle est créée au lancement du fichier Formjson.py si elle n'existe pas).

##### POST (Postconditions)

- La fonction retourne une chaîne JSON contenant une liste avec un objet par ticket de la table.
- Chaque objet contient quatre clés : « référence » (id), « arrivée » (heure_entree), « sortie » (heure_sortie) et « payé » (paid_ticket).
- Si le ticket n'a pas encore d'heure de sortie, la clé « sortie » vaut null.
- Si le ticket n'a pas encore été payé, la clé « payé » vaut null ; elle vaut 1 une fois le paiement confirmé.
- Les accents sont conservés et le JSON est mis en forme pour être lisible.
- Si la table est vide, la fonction retourne "[]".
- La base de données n'est pas modifiée.

Remarque : si la connexion est fermée, une erreur est levée.

### toPandas()

Méthode concernant la F-07 : Superviser le parking

#### Signature de la méthode

`def toPandas(connexion):`

- Nom : `toPandas`
- Paramètre : `connexion`
- Type du paramètre : `sqlite3.Connection`
- Type de retour : `pandas.DataFrame`
- Description : Récupère les tickets au format JSON grâce à FormatJson(), les convertit en tableau Pandas (DataFrame), affiche ce tableau dans la console et le retourne.

#### Code repository

- Repository : [Formjson.py](https://github.com/maxdrk/Gestion-de-parking-2026/blob/MVP/tickets/Formjson.py#L26-L30)
- Fichier : `Formjson.py`
- Fonction : `toPandas()`
- Emplacement : `Lignes 26 à 30.`

#### Tableau des valeurs d'entrée / sortie

|Type|Nom|Type de données|Description|
|---|---|---|---|
|Entrée|connexion|sqlite3.Connection|Connexion active à la base de données SQLite.|
|Sortie|dataframe|pandas.DataFrame|Tableau avec une ligne par ticket et les colonnes référence, arrivée, sortie, payé.|
|Sortie|Tableau vide|pandas.DataFrame|Tableau vide si la table tickets est vide.|
|Affichage|console|texte|Le tableau est affiché avec print().|

#### Spécification PRE / POST

##### PRE (Préconditions)

- Une connexion ouverte à la base de données SQLite doit être fournie.
- La table tickets doit exister avec les colonnes id, heure_entree, heure_sortie et paid_ticket (elle est créée au lancement du fichier Formjson.py si elle n'existe pas).
- La bibliothèque pandas doit être installée et chargeable.

##### POST (Postconditions)

Si la table contient des tickets :

- Le DataFrame contient une ligne par ticket et quatre colonnes : référence, arrivée, sortie et payé.
- Un ticket sans heure de sortie a une case vide  dans la colonne sortie.
- Un ticket non payé a une case vide dans la colonne payé ; un ticket payé a la valeur 1.0.
- Le DataFrame est affiché dans la console puis retourné.

Si la table est vide :

- Un tableau vide est affiché puis retourné.

Dans tous les cas, la base de données n'est pas modifiée.

Utilisation de l'IA : Claude (Opus 5.5) a été utilisé pour m'aider à mettre en forme les spécifications et les tableaux d'entrée/sortie de ces deux méthodes.