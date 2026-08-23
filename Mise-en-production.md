# Mise en production

## Compte Colissimo

Colissimo ne fournit pas de compte de test public. Ouvrez un contrat Colissimo
Entreprise ; les identifiants reçus fonctionnent sur l'environnement sandbox et
en production (`ws.colissimo.fr`).

L'API Suivi de La Poste dispose, elle, d'un bac à sable gratuit sur
https://developer.laposte.fr.

## Checklist

- [ ] `make init && make up`, vérifier que les transporteurs de démo se chargent.
- [ ] Saisir les identifiants réels, cliquer sur **Tester la connexion**.
- [ ] Remplacer les grilles de démo par vos tarifs contractuels.
- [ ] Compléter la zone B si vous expédiez à l'international.
- [ ] Générer une vraie étiquette de bout en bout.
- [ ] Vérifier le format d'étiquette accepté par votre version de `roulier`.
- [ ] Tester une sélection de point de retrait avec les identifiants réels.

Le détail technique est dans
[DEVELOPMENT.md](https://github.com/roekish-org/odoo-delivery-laposte/blob/19.0/DEVELOPMENT.md).
