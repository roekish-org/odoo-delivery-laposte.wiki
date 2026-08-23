# roekish_delivery_laposte

Module Odoo 19 pour expédier avec La Poste / Colissimo : tarification,
étiquettes, suivi et points de retrait.

## Pages

- [[Installation]]
- [[Configuration]]
- [[Tarification]]
- [[Points de retrait|Points-de-retrait]]
- [[Mise en production|Mise-en-production]]

## En bref

Le module ajoute un type de transporteur `laposte` au framework de livraison
natif d'Odoo. La tarification vient d'une grille éditable ou des règles Odoo.
Les étiquettes passent par la librairie `roulier`, les points de retrait par le
web service Colissimo.

Une seule dépendance de module (`stock_delivery`). Les librairies `roulier` et
`zeep` sont optionnelles et importées à la demande.

Le dépôt : https://github.com/roekish-org/odoo-delivery-laposte
