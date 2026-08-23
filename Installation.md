# Installation

## Dépendances Python

```bash
pip install roulier zeep
```

`roulier` sert aux étiquettes, `zeep` à la recherche de points de retrait. La
tarification fonctionne sans ces librairies. Si elles manquent, la
fonctionnalité concernée renvoie un message clair au lieu de planter.

## Installer le module

1. Copiez le dossier `roekish_delivery_laposte/` dans votre `addons_path`.
2. Mettez à jour la liste des applications.
3. Installez **Delivery Carrier La Poste / Colissimo** depuis *Applications*.

À l'installation, l'administrateur principal reçoit le groupe *Administrateur
La Poste*, donc la configuration est accessible tout de suite.

## Démo Docker

Pour tester sans rien installer localement :

```bash
make init   # image + base de démo avec données
make up     # http://localhost:8069  (admin / admin)
make test   # tests du module
```
