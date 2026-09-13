# roekish_delivery_laposte

Module Odoo 19 pour expédier avec La Poste : Colissimo (tarification,
étiquettes, suivi, points de retrait) et Delivengo (petites marchandises à
l'international, étiquettes et documents douaniers).

## Pages

- [[Installation]]
- [[Configuration]]
- [[Tarification]]
- [[Points de retrait|Points-de-retrait]]
- [[Delivengo]]
- [[Mise en production|Mise-en-production]]

## En bref

Le module ajoute deux types de transporteur au framework de livraison natif
d'Odoo : `laposte` (Colissimo) et `delivengo`. La tarification vient d'une
grille éditable ou des règles Odoo. Les étiquettes Colissimo passent par la
librairie `roulier`, les points de retrait par le web service Colissimo. Les
envois Delivengo passent par l'API REST MyDelivengo, sans librairie
supplémentaire.

Une seule dépendance de module (`stock_delivery`). Les librairies `roulier` et
`zeep` sont optionnelles et importées à la demande.

Le dépôt : https://github.com/roekish-org/odoo-delivery-laposte
