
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
  - `connection` est une connexion SQLite ouverte vers une base qui contient la table `tickets` (colonnes `id`, `heure_entree`, `heure_sortie`).
  - `ticket_id` est un entier.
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

