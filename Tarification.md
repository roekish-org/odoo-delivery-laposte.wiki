# Tarification

Le prix de livraison se calcule dans cet ordre :

1. Un point d'extension `_laposte_get_live_price` (vide par défaut, car La Poste
   n'expose pas d'API de cotation en temps réel).
2. Si la méthode est **grille**, le prix vient de la grille tarifaire du
   transporteur, par zone et tranche de poids.
3. Si la méthode est **règles Odoo**, le moteur `base_on_rule` s'applique.

Le prix est exprimé dans la devise de la société.

## Zones

La zone de destination est déduite du pays :

| Zone | Contenu |
|---|---|
| FR | France métropolitaine, Monaco, Andorre |
| OM1 / OM2 | Outre-mer, zones 1 et 2 |
| EU | Union européenne + Suisse |
| UK | Royaume-Uni |
| INTB / INTC | International, zones B et C |

## Éditer la grille

La grille est éditable directement sur le transporteur (onglet La Poste, tableau
des tarifs). Les données de démo contiennent les tarifs Colissimo 2026 publics.
Remplacez-les par vos tarifs négociés.

Une ligne = une zone + un poids maximum + un prix. La recherche prend la
première ligne dont le poids maximum couvre le colis.

## Liste des pays de la zone B

La zone B est fournie avec un sous-ensemble représentatif de pays. Complétez-la
depuis les grilles officielles de La Poste avant de figer vos prix
internationaux. Le mapping est dans `models/delivery_carrier.py`.
