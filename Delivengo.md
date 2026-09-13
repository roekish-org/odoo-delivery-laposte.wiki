# Delivengo

Delivengo est l'offre de La Poste pour les petites marchandises à
l'international : envois suivis jusqu'à 2 kg, vers plus de 190 pays, avec ou
sans contrat (Delivengo easy ou Delivengo Profil). Le module l'ajoute comme
fournisseur **La Poste / Delivengo**, à côté de Colissimo.

## Ce que fait le module

- **Tarification** sur deux zones (UE + Royaume-Uni, reste du monde) et des
  tranches de poids, ou avec les règles Odoo. Les destinations en France et
  Outre-mer et les colis de plus de 2 kg sont refusés : utilisez Colissimo.
- **Étiquette** générée à la validation du bon de livraison via l'API REST
  MyDelivengo 2.5, avec le numéro de suivi sur le bon.
- **Documents douaniers** CN22/CN23 générés par Delivengo pour les destinations
  hors union douanière de l'UE (Royaume-Uni et Suisse compris), joints au bon
  de livraison avec l'étiquette.
- **Annulation** : annuler l'expédition dans Odoo supprime l'envoi sur
  MyDelivengo.
- **Test de connexion** avec la clé API.

## Données requises

Sur la société : adresse complète en France et un numéro de portable français
(ou le champ *Mobile expéditeur* du transporteur).

Sur le client : adresse complète, téléphone ou email, et l'État pour les
États-Unis.

Sur les produits exportés hors UE (onglet Inventaire de la fiche produit) :

- **Code SH** de 6 à 10 chiffres. Vers les États-Unis, Delivengo exige un code
  du référentiel HTSUS à 10 chiffres et une description en anglais.
- **Poids**.
- **Pays d'origine** (pays de fabrication). À défaut, le pays de la société.

La valeur déclarée vient de la ligne de commande (prix unitaire remisé) ou du
prix de vente du produit. Le numéro de facture est celui de la facture client
validée, sinon le numéro de la commande. Les frais de port déclarés viennent de
la grille tarifaire du transporteur ; Delivengo exige une valeur supérieure à
zéro vers la zone 2.

## Erreurs renvoyées par Delivengo

Les contrôles de l'API (mots interdits dans les noms, caractères non latins,
champs manquants) reviennent en erreur détaillée, chemin du champ compris, avec
la clé API masquée. Delivengo limite l'API à 15 requêtes par 5 secondes ; en
cas de dépassement, réessayez quelques secondes plus tard.
