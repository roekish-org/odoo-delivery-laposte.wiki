# Points de retrait

Pour les transporteurs relais (code produit `A2P` ou `BPR`), un bouton
**Choisir un point de retrait** apparaît sur le devis et sur le bon de
livraison.

## Fonctionnement

1. Le bouton ouvre un assistant, pré-rempli avec le code postal du client.
2. **Rechercher** interroge le web service Colissimo Point Retrait.
3. L'utilisateur sélectionne un point dans la liste.
4. Le point est enregistré et envoyé à Colissimo (`pickupLocationId`) sur
   l'étiquette.

## Sans identifiants

Sans identifiants Colissimo configurés, l'assistant renvoie trois points de
démonstration. Le flux reste testable sans compte.

## Propagation devis vers livraison

Un point choisi sur le devis est recopié sur le bon de livraison à la
confirmation de la commande, sauf si un point y est déjà défini.
