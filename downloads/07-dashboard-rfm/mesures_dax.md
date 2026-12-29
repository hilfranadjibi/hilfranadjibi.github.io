# Mesures DAX du modèle (vérifiées dans Power BI Desktop)

Table de faits `fait_factures` : une ligne par facture. Les 10 mesures sont rangées dans cette table.
Relations : `fait_factures[client_id]` vers `dim_clients[client_id]`, `fait_factures[date_jour]` vers `dim_date[date_jour]`, `dim_clients[segment]` vers `dim_segments[segment]` (plusieurs à un, sens unique).
Pour afficher les segments dans un visuel, utilisez `dim_segments[segment]` (triés par `ordre`).

```dax
CA = SUM ( fait_factures[montant] )

Nb clients = DISTINCTCOUNT ( fait_factures[client_id] )

Nb factures = DISTINCTCOUNT ( fait_factures[facture] )

Panier moyen = DIVIDE ( [CA], [Nb factures] )

-- Part du CA total, quel que soit le filtre en cours sur les segments
% CA = DIVIDE ( [CA], CALCULATE ( [CA], ALL ( dim_clients ) ) )

% clients = DIVIDE ( [Nb clients], CALCULATE ( [Nb clients], ALL ( dim_clients ) ) )

-- Clients ayant acheté une seule fois
Clients 1 achat = CALCULATE ( [Nb clients], dim_clients[nb_commandes] = 1 )

% clients 1 achat = DIVIDE ( [Clients 1 achat], [Nb clients] )

-- Mois précédent et évolution
CA mois précédent = CALCULATE ( [CA], DATEADD ( dim_date[date_jour], -1, MONTH ) )
Évolution mensuelle = DIVIDE ( [CA] - [CA mois précédent], [CA mois précédent] )
```

## Mesures d'affichage et colonnes ajoutées pour le rapport
```dax
-- Texte, pour afficher les nombres complets dans les cartes (la carte abrège sinon : 17M)
CA affiché = FORMAT ( [CA], "#,0" ) & " £"
Clients affichés = FORMAT ( [Nb clients], "#,0" )
Factures affichées = FORMAT ( [Nb factures], "#,0" )
Clients 1 achat affichés = FORMAT ( [Clients 1 achat], "#,0" )
-- Colonnes calculées : dim_clients[Tranche commandes] (1, 2, 3 à 4, 5 à 9, 10 et plus) et dim_date[Tri mois] = annee * 100 + mois_num (tri chronologique des mois)
``` dans Power BI (requête DAX, 29/12/2026)
| Mesure | Valeur obtenue | Attendu |
|---|---|---|
| CA | 17 068 016,12 £ | environ 17 068 016 £ |
| Nb clients | 5 852 | 5 852 |
| Nb factures | 36 594 | 36 594 |
| Panier moyen | 466,42 £ | 466 £ |
| % clients 1 achat | 28 % (27,6 %) | 27,6 % |
| % CA, segment Champions | 65 % | 65,0 % |
| CA mois précédent (nov. 2010 = CA oct. 2010) | 1 011 556,75 £ | 1 011 556,75 £ |

Si une valeur diffère : vérifiez d'abord les relations, avant le DAX.

## Choix de modélisation
- `client_id` en texte : c'est un identifiant, on ne l'additionne pas.
- `DIVIDE` plutôt que `/` : renvoie vide au lieu d'une erreur si le dénominateur est nul.
- `DISTINCTCOUNT` pour les clients : un client apparaît sur plusieurs factures.
- Colonnes techniques masquées (`montant`, `facture`, `client_id`, etc.) pour obliger à passer par les mesures.
- « Date/heure automatique » désactivée : la table `dim_date` fait foi.
