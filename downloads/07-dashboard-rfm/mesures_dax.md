# Mesures DAX (à écrire VOUS-MÊME en suivant le guide ; ceci est la correction)

Table `fait_factures` : facture, client_id, pays, montant, nb_lignes, quantite, date_jour.
Chaque mesure se range dans une table dédiée `_Mesures` (bonne pratique).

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

-- CA du mois précédent et évolution
CA mois précédent = CALCULATE ( [CA], DATEADD ( dim_date[date_jour], -1, MONTH ) )
Évolution mensuelle = DIVIDE ( [CA] - [CA mois précédent], [CA mois précédent] )
```

## Contrôles obligatoires (votre rapport doit afficher exactement ces valeurs)
| Mesure | Valeur attendue |
|---|---|
| CA (total) | environ 17 068 016 £ |
| Nb clients | 5 852 |
| Nb factures | 36 594 |
| % CA, segment Champions | 65,0 % |
| % clients 1 achat | 27,6 % |

Si une valeur diffère : le modèle (relations) est faux, pas le DAX. Vérifiez d'abord les relations.
