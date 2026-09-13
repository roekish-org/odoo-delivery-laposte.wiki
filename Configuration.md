# Configuration

Allez dans *Inventaire > Configuration > Méthodes d'expédition* et créez une
méthode avec le fournisseur **La Poste / Colissimo**.

## Onglet La Poste

- **Numéro de contrat** et **mot de passe** : vos identifiants Colissimo. Ces
  champs ne sont lisibles que par le groupe *Administrateur La Poste*.
- **Produit Colissimo** : Domicile, Point Retrait, Outre-mer, etc.
- **Format d'étiquette** : PDF ou ZPL selon votre imprimante.
- **Méthode de tarification** : grille La Poste ou règles Odoo.

Cliquez sur **Tester la connexion** pour vérifier vos identifiants. Colissimo
répond `errorCode 0` en cas de succès. Un mauvais identifiant renvoie le code
201.

## Niveau d'intégration

Réglez le niveau d'intégration sur **Calculer le tarif et créer l'expédition**
pour que l'étiquette se génère à la validation du bon de livraison.

## Adresse expéditeur

L'expéditeur est votre société. Renseignez une adresse complète (rue, code
postal, ville, pays, téléphone). Colissimo refuse les adresses incomplètes.

## Onglet Delivengo

Pour les petites marchandises à l'international (2 kg maximum), créez une
méthode avec le fournisseur **La Poste / Delivengo**. L'onglet Delivengo
regroupe :

- **Clé API** : depuis MyDelivengo, *Mon compte > Clé API*. Lisible par le
  groupe *Administrateur La Poste* uniquement.
- **Mobile expéditeur** : un numéro de portable français, exigé par Delivengo.
  À défaut, le téléphone de la société est utilisé.
- **Produit Delivengo** : Suivi, Economique ou Prioritaire, selon les supports
  activés sur votre compte.
- **Format d'étiquette** : PDF 10x15, planche A4, ZPL 203 ou 300 dpi.
- **Nature de l'envoi** : imprimée sur la déclaration douanière.
- **Méthode de tarification** : grille (zones Delivengo) ou règles Odoo.

Le bouton **Tester la connexion** lit le titulaire du compte avec la clé API.
Le détail est sur la page [[Delivengo]].
