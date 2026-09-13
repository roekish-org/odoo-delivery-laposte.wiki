# Mise en production

## Compte Colissimo

Colissimo ne fournit pas de compte de test public. Ouvrez un contrat Colissimo
Entreprise ; les identifiants reçus fonctionnent sur l'environnement sandbox et
en production (`ws.colissimo.fr`).

L'API Suivi de La Poste dispose, elle, d'un bac à sable gratuit sur
https://developer.laposte.fr.

## Compte Delivengo

Delivengo ne fournit pas de bac à sable public. Créez un compte Delivengo easy
(gratuit, sans contrat, SIRET obligatoire) ou ouvrez un contrat Delivengo
Profil, puis récupérez la clé API dans *Mon compte > Clé API*. L'entête
`api-creation-mode: simulation` de l'API permet de valider un envoi sans le
créer.

## Checklist

- [ ] `make init && make up`, vérifier que les transporteurs de démo se chargent.
- [ ] Saisir les identifiants réels, cliquer sur **Tester la connexion**.
- [ ] Remplacer les grilles de démo par vos tarifs contractuels.
- [ ] Compléter la zone B si vous expédiez à l'international.
- [ ] Générer une vraie étiquette de bout en bout.
- [ ] Vérifier le format d'étiquette accepté par votre version de `roulier`.
- [ ] Tester une sélection de point de retrait avec les identifiants réels.
- [ ] Delivengo : coller la clé API, **Tester la connexion**, renseigner le
      mobile expéditeur, les codes SH et poids des produits exportés, puis
      créer un envoi réel hors UE et vérifier l'étiquette et la CN23.

Le détail technique est dans
[DEVELOPMENT.md](https://github.com/roekish-org/odoo-delivery-laposte/blob/19.0/DEVELOPMENT.md).
