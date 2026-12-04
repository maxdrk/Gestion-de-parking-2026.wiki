## Liam Bruyere

### 1. `calculerTarif`

**Signature :**

```python
@staticmethod
def calculerTarif(entree, sortie)
```

`entree` et `sortie` sont des `datetime` ; la méthode renvoie un `float` (montant en euros).

**Tests :** [tests/test_ticket.py, classe `TestCalculerTarif` (10 tests)](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_ticket.py#L12-L42)

**Méthode testée :** [gui/ticket.py, lignes 73 à 78](https://github.com/maxdrk/Gestion-de-parking-2026/blob/2083e19bc29f19109ad8c02bd6db7a38860a7281/gui/ticket.py#L73-L78)

**Spécification :**

- **PRE :** `entree` et `sortie` sont des objets `datetime`.
- **POST :** renvoie le prix du stationnement en euros :
  - 0 si la durée est de 30 minutes ou moins (ou si la sortie est avant l'entrée) ;
  - sinon 0,30 € par quart d'heure entamé au-delà des 30 premières minutes ;
  - au maximum 12 €.

  Ne modifie rien.

**Tableau des valeurs** (entrée fixée au 02/12/2026 à 08:00) :

| Sortie | Durée | Sortie attendue | Type de cas | Test |
| --- | --- | --- | --- | --- |
| 02/12/2026 08:10 | 10 min | 0,00 € | cas général (zone gratuite) | `test10MinutesGratuit` |
| 02/12/2026 08:30 | 30 min | 0,00 € | limite : dernière minute gratuite | `test30MinutesGratuit` |
| 02/12/2026 08:31 | 31 min | 0,30 € | limite : première minute payante | `test31MinutesUnQuartDHeure` |
| 02/12/2026 08:45 | 45 min | 0,30 € | limite : fin du 1er quart d'heure | `test45MinutesUnQuartDHeure` |
| 02/12/2026 08:46 | 46 min | 0,60 € | limite : début du 2e quart d'heure | `test46MinutesDeuxQuartsDHeure` |
| 02/12/2026 10:00 | 2 h | 1,80 € | cas général (zone payante) | `testDeuxHeures` |
| 02/12/2026 18:15 | 10 h 15 | 11,70 € | limite : juste sous le plafond | `testJusteSousLePlafond` |
| 02/12/2026 18:30 | 10 h 30 | 12,00 € | limite : plafond atteint | `testPlafondAtteint` |
| 03/12/2026 08:00 | 24 h | 12,00 € | cas général (au-delà du plafond) | `testPlafondDepasse` |
| 02/12/2026 07:55 | −5 min | 0,00 € | cas particulier : sortie avant l'entrée | `testSortieAvantEntreeGratuit` |

Remarque : le résultat est un nombre à virgule non arrondi (2 h donne `1.7999999999999998` en Python) ; les valeurs attendues sont donc comparées à deux décimales près.

### 2. `normaliserPlaque`

**Signature :**

```python
@staticmethod
def normaliserPlaque(saisie: str) -> str
```

**Tests :** [tests/test_ticket.py, classe `TestNormaliserPlaque` (10 tests)](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_ticket.py#L44-L81)

**Méthode testée :** [gui/ticket.py, lignes 27 à 32](https://github.com/maxdrk/Gestion-de-parking-2026/blob/2083e19bc29f19109ad8c02bd6db7a38860a7281/gui/ticket.py#L27-L32)

**Spécification :**

- **PRE :** aucune.
- **POST :** renvoie la plaque au format belge `C-LLL-CCC` en majuscules (un chiffre 1 ou 2, trois lettres, trois chiffres), par exemple `1-ABC-123`. Les espaces et les tirets de la saisie sont ignorés. Ne modifie rien.
- **Exception ValueError :** si la saisie, une fois les espaces et tirets retirés, n'est pas un chiffre 1 ou 2 suivi de trois lettres et de trois chiffres.

**Tableau des valeurs :**

| Saisie | Sortie attendue | Type de cas | Test |
| --- | --- | --- | --- |
| `"1-ABC-123"` | `"1-ABC-123"` | cas général : déjà au bon format | `testPlaqueDejaNormalisee` |
| `"1abc123"` | `"1-ABC-123"` | cas général : sans tirets, en minuscules | `testPlaqueSansTiretsMinuscules` |
| `" 2 abc 123 "` | `"2-ABC-123"` | cas général : avec des espaces | `testPlaqueAvecEspaces` |
| `"0-ABC-123"` | `ValueError` | limite : premier chiffre trop petit | `testPremierChiffre0Refuse` |
| `"3-ABC-123"` | `ValueError` | limite : premier chiffre trop grand | `testPremierChiffre3Refuse` |
| `"1-AB-123"` | `ValueError` | limite : une lettre de moins | `testDeuxLettresRefuse` |
| `"1-ABCD-123"` | `ValueError` | limite : une lettre de plus | `testQuatreLettresRefuse` |
| `"1-ABC-12"` | `ValueError` | limite : un chiffre de moins | `testDeuxChiffresRefuse` |
| `"AB-123-CD"` | `ValueError` | exception : plaque française | `testPlaqueFrancaiseRefusee` |
| `""` | `ValueError` | exception : saisie vide | `testPlaqueVideRefusee` |

### 3. `lireNumeroTicket`

**Signature :**

```python
def lireNumeroTicket(self ,saisie : str) -> int
```

**Tests :** [tests/test_ticket.py, classe `TestLireNumeroTicket` (8 tests)](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_ticket.py#L84-L118)

**Méthode testée :** [gui/ticket.py, lignes 20 à 25](https://github.com/maxdrk/Gestion-de-parking-2026/blob/2083e19bc29f19109ad8c02bd6db7a38860a7281/gui/ticket.py#L20-L25)

**Spécification :**

- **PRE :** aucune.
- **POST :** renvoie le numéro de ticket saisi sous forme d'entier, les espaces autour étant ignorés. Ne modifie rien.
- **Exception ValueError :** si la saisie n'est pas un nombre entier strictement positif.

**Tableau des valeurs :**

| Saisie | Sortie attendue | Type de cas | Test |
| --- | --- | --- | --- |
| `"12"` | `12` | cas général | `testNumeroValide` |
| `" 7 "` | `7` | cas général : espaces ignorés | `testEspacesIgnores` |
| `"1"` | `1` | limite : plus petit numéro valide | `testPremierTicket` |
| `"0"` | `ValueError` | limite : juste en dessous | `testZeroRefuse` |
| `""` | `ValueError` | exception : saisie vide | `testSaisieVideRefusee` |
| `"abc"` | `ValueError` | exception : lettres | `testLettresRefusees` |
| `"-3"` | `ValueError` | exception : nombre négatif | `testNegatifRefuse` |
| `"1.5"` | `ValueError` | exception : nombre décimal | `testDecimalRefuse` |

### Exécution des tests

Depuis la racine du projet, exécuter la commande suivante.

```bash
python3 -m unittest -v tests.test_ticket  
```

---
## Gregory Kabasele

### 1. `payer`

**Signature :**

```python
def payer(self, ticketId=None):
```

`ticketId` est un `int` ou `None`. La méthode renvoie un `float` (montant payé en euros) ou `None`.

**Tests :** [tests/test_paiement.py, classe `TestPayer` (9 tests)](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_paiement.py)

**Méthode testée :** [gui/ticket.py, lignes 112 à 143](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/gui/ticket.py#L112-L143)

**Spécification :**

- **PRE :** l'objet `Ticket` est créé (base ouverte, table `tickets` existante) ; `ticketId` est un entier ou `None`.
- **POST :**
  - si `ticketId` vaut `None`, le numéro est demandé à l'agent ; une saisie annulée renvoie `None` ;
  - si le ticket est inexistant, encore ouvert ou déjà payé : un message est affiché, la méthode renvoie `None` et ne modifie rien ;
  - sinon, le montant `calculerTarif(entree, sortie)` est affiché :
    - si l'agent confirme, `paid_ticket` passe à 1 et le montant est renvoyé ;
    - s'il refuse, la méthode renvoie `None` et ne modifie rien.

**Tableau des valeurs** (entrée fixée au 02/12/2026 à 08:00) :

| Ticket                                 | Confirmation | Sortie attendue | Base après | Type de cas                       | Test                             |
| -------------------------------------- | ------------ | --------------- | ---------- | --------------------------------- | -------------------------------- |
| saisie annulée (`None`)                | -            | `None`          | inchangée  | cas particulier : annulation      | `testSaisieAnnulee`              |
| n° saisi dans la fenêtre, sortie 10:00 | Oui          | 1,80 €          | payé       | cas général : numéro demandé      | `testNumeroSaisiDansLaFenetre`   |
| n° 99 (inexistant)                     | -            | `None`          | inchangée  | erreur : ticket inexistant        | `testTicketInexistant`           |
| sortie : en cours                      | -            | `None`          | inchangée  | erreur : véhicule non sorti       | `testTicketToujoursOuvert`       |
| sortie 10:00, déjà payé                | -            | `None`          | inchangée  | erreur : double paiement          | `testTicketDejaPaye`             |
| sortie 10:00 (2 h)                     | Oui          | 1,80 €          | payé       | cas général                       | `testPaiementConfirmeDeuxHeures` |
| sortie 10:00 (2 h)                     | Non          | `None`          | inchangée  | cas particulier : paiement refusé | `testPaiementAnnule`             |
| sortie 08:30 (30 min)                  | Oui          | 0,00 €          | payé       | limite : dernière minute gratuite | `test30MinutesGratuit`           |
| sortie 03/12 08:00 (24 h)              | Oui          | 12,00 €         | payé       | limite : plafond                  | `testPlafondAtteint`             |

### 2. `obtenirDonneesRecu`

**Signature :**

```python
def obtenirDonneesRecu(self, ticketId):
```

`ticketId` est un `int`. La méthode renvoie un `dict` (données du reçu) ou `None`.

**Tests :** [tests/test_paiement.py, classe `TestObtenirDonneesRecu` (8 tests)](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_paiement.py)

**Méthode testée :** [gui/ticket.py, lignes 80 à 98](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/gui/ticket.py#L80-L98)

**Spécification :**

- **PRE :** l'objet `Ticket` est créé ; la table `tickets` contient `plaque`, `heure_entree`, `heure_sortie` et `paid_ticket` (heures au format `AAAA-MM-JJ HH:MM:SS`) ; `ticketId` est un entier.
- **POST :**
  - si le ticket existe, est sorti et est payé, renvoie `{plaque, ticket_id, entree, sortie, total}`, avec `entree` et `sortie` en `datetime` et `total = calculerTarif(entree, sortie)` ;
  - sinon, renvoie `None`.

  Ne modifie rien.

**Tableau des valeurs** (entrée fixée au 02/12/2026 à 08:00, plaque `1-ABC-123`) :

| Ticket | Sortie attendue | Type de cas | Test |
| --- | --- | --- | --- |
| n° 99 (inexistant) | `None` | erreur : ticket inexistant | `testTicketInexistant` |
| sortie : en cours | `None` | erreur : véhicule non sorti | `testTicketToujoursOuvert` |
| sortie 10:00, non payé | `None` | erreur : pas encore payé | `testTicketSortiNonPaye` |
| sortie 10:00, payé | `{plaque: "1-ABC-123", entree: 02/12 08:00, sortie: 02/12 10:00, total: 1,80 €}` | cas général | `testTicketPayeDeuxHeures` |
| sortie 10:00, payé, sans plaque | `plaque: None` | cas particulier : plaque absente | `testPlaqueAbsente` |
| sortie 08:30, payé | `total: 0,00 €` | limite : dernière minute gratuite | `test30MinutesGratuit` |
| sortie 03/12 08:00, payé | `total: 12,00 €` | limite : plafond | `testPlafondAtteint` |
| sortie 10:00, non payé | `paid_ticket` reste à 0 | vérification : aucune modification | `testNeModifiePasLaBase` |


### 3. `verifCapacity`

**Signature :**

```python
def verifCapacity(self):
```

Aucun paramètre (la capacité est donnée à la création de `Parking`, 220 par défaut). La méthode renvoie un `int` (places restantes), ou `False` en cas d'erreur.

**Tests :** [tests/test_paiement.py, classe `TestVerifCapacity` (6 tests)](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_paiement.py)

**Méthode testée :** [classe/parking.py, lignes 8 à 14](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/classe/parking.py#L8-L14)

**Spécification :**

- **PRE :** l'objet `Parking` est créé avec une capacité entière ≥ 0 ; la base `tickets.db` est accessible.
- **POST :**
  - renvoie `capacité − nombre de tickets dont heure_sortie est NULL` (la valeur peut être négative) ;
  - en cas d'erreur SQL, renvoie `False`.

  Ne modifie rien.

**Tableau des valeurs :**

| Capacité | Tickets en base | Sortie attendue | Type de cas | Test |
| --- | --- | --- | --- | --- |
| 220 | aucun | 220 | cas général : parking vide | `testParkingVide` |
| 220 | 3 en cours, 2 sortis | 217 | cas général : seuls les présents comptent | `testSeulsLesVehiculesPresentsComptent` |
| 220 | 220 en cours | 0 | limite : parking complet | `testParkingComplet` |
| 220 | 221 en cours | −1 | cas particulier : surcapacité | `testSurcapaciteNegatif` |
| 5 | 3 en cours | 2 | cas particulier : capacité personnalisée | `testCapacitePersonnalisee` |
| 220 | table supprimée | `False` | erreur : base inaccessible | `testErreurBaseRenvoieFalse` |

### Exécution des tests

Depuis la racine du projet, exécuter la commande suivante.

```bash
python3 -m unittest -v tests.test_paiement  
```

## Maxime Derick

#### `testVerifSqlConserveLesTickets`

**Signature** : `def testVerifSqlConserveLesTickets(self):`



| Entrée ou état initial | Action | Sortie attendue |
| --- | --- | --- |
| Table `tickets` vide après `setUp()` | Insérer un ticket, appeler `verifSql()`, puis exécuter `SELECT COUNT(*) FROM tickets` | `fetchone()` renvoie `(1,)`. |

**PRE** : La table `tickets` est vide et la connexion de test est ouverte.

**POST** : Après l’insertion et le nouvel appel à `verifSql()`, la table contient toujours une ligne. L’assertion contrôle le nombre de lignes.

#### `testInsertionValeursParDefautEtCommit`

**Signature** : `def testInsertionValeursParDefautEtCommit(self):`


| Entrée ou état initial | Action | Sortie attendue |
| --- | --- | --- |
| Table `tickets` vide et aucune valeur fournie | Exécuter `INSERT INTO tickets DEFAULT VALUES`, puis lire le ticket par son identifiant depuis une deuxième connexion | La deuxième connexion trouve le ticket. |
| Ligne lue depuis la deuxième connexion | Examiner `heure_entree`, `heure_sortie` et `paid_ticket` | L’heure d’entrée est renseignée, l’heure de sortie vaut `None` et le paiement vaut `0`. |

**PRE** : La connexion de test est ouverte, la table est vide et le dossier courant est celui de la base temporaire.

**POST** : Le ticket inséré est visible depuis une deuxième connexion, ce qui vérifie que l’insertion a été validée. Les trois valeurs par défaut correspondent aux assertions.

#### `testModificationEtSuppression`

**Signature** : `def testModificationEtSuppression(self):`


| Entrée ou état initial | Action | Sortie attendue |
| --- | --- | --- |
| Ticket inséré par le test, identifié par `ticketId`, et valeur `True` | Modifier `paid_ticket` avec `UPDATE`, puis relire la valeur du paiement | `fetchone()` renvoie `(1,)`. |
| Même identifiant `ticketId` | Supprimer le ticket avec `DELETE`, puis rechercher cet identifiant | `fetchone()` renvoie `None`. |

**PRE** : La table `tickets` est vide et la connexion est ouverte. Le test insère le ticket et récupère son identifiant avant de le modifier.

**POST** : La valeur lue après la modification vaut `1`. Après la suppression, la recherche ne trouve plus le ticket.

### Exécution des tests

Depuis la racine du projet, exécuter la commande suivante.

```bash
python3 -m unittest -v tests.testUnits 
```

## Vladyslav Volodichev — Gestion des tickets

La classe `TestGestionTicket` contient six tests pour trois méthodes de la classe `Ticket`. Chaque test utilise une base SQLite créée dans un répertoire temporaire. Les boîtes de dialogue sont simulées, et les tests de sortie utilisent une date et une heure fixes.

- [Méthodes testées — `gui/ticket.py`](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/gui/ticket.py)
- [Classe `TestGestionTicket` — `tests/test_gestion_ticket.py`](https://github.com/maxdrk/Gestion-de-parking-2026/blob/dev/tests/test_gestion_ticket.py)

### 1. `enter`

**Appel testé** — `ticket.enter(plaque)`

**Spécification**

À partir d’une plaque valide, `enter` crée un ticket avec la plaque normalisée et renvoie l’identifiant du ticket créé. Les tickets déjà enregistrés conservent leurs identifiants et leurs plaques.

| État initial | Plaque saisie | Résultat attendu | Type de cas | Test |
| --- | --- | --- | --- | --- |
| La table `tickets` est vide | `"1 abc 123"` | Un identifiant est renvoyé. Le ticket correspondant contient la plaque `1-ABC-123`. | Création avec normalisation | `testEnterCreeUnTicketAvecPlaqueNormalisee` |
| Un ticket existe avec la plaque `1-ABC-123` | `"2 def 456"` | La table contient les deux tickets. Le premier conserve son identifiant et sa plaque. Le second a un identifiant distinct et la plaque `2-DEF-456`. | Ajout avec un ticket existant | `testEnterConserveLeTicketExistant` |

### 2. `sortie`

**Appel testé** — `ticket.sortie(ticket_id)`

**Spécification**

Pour un ticket ouvert, `sortie` enregistre l’heure courante dans son champ `heure_sortie`. Les autres tickets conservent leur heure de sortie. Dans les deux tests, l’horloge est fixée au 4 décembre 2026 à 10 h 00.

| État initial | Action | Résultat attendu | Type de cas | Test |
| --- | --- | --- | --- | --- |
| Un ticket est ouvert et son champ `heure_sortie` vaut `None` | Enregistrer sa sortie | Le champ `heure_sortie` vaut `2026-12-04 10:00:00`. | Sortie d’un véhicule | `testSortieEnregistreHeureDeSortie` |
| Deux tickets sont ouverts | Enregistrer la sortie du premier | Le premier reçoit l’heure `2026-12-04 10:00:00`. Le champ `heure_sortie` du second reste à `None`. | Mise à jour du seul ticket sélectionné | `testSortieModifieUniquementLeTicketConcerne` |

### 3. `supprimer`

**Appel testé** — `ticket.supprimer(ticket_id)`

**Spécification**

Pour un ticket existant, `supprimer` demande une confirmation. Si l’utilisateur confirme, le ticket est supprimé de la base. Si l’utilisateur annule, le ticket reste en base avec les mêmes données. Les deux tests vérifient que la boîte de confirmation est appelée une seule fois.

| État initial | Réponse simulée | Résultat attendu | Type de cas | Test |
| --- | --- | --- | --- | --- |
| Le ticket existe en base | Confirmation (`True`) | Le ticket est supprimé. `getId(ticket_id)` renvoie `None`. | Suppression confirmée | `testSupprimerEffaceLeTicketApresConfirmation` |
| Le ticket existe et ses données sont lues avant l’appel | Annulation (`False`) | `getId(ticket_id)` renvoie les mêmes données qu’avant l’appel. | Suppression annulée | `testSupprimerConserveLeTicketSiAnnule` |

### Exécution des tests

Depuis la racine du projet, exécuter la commande suivante.

```bash
python3 -m unittest -v tests.test_gestion_ticket
```