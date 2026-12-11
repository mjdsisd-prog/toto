# Stova — gestion de stock IT (v26)

Application de gestion de stock informatique mono-fichier, sans serveur ni dépendance : tout tient dans `index.html`.

- **En ligne** : https://mjdsisd-prog.github.io/toto/
- **Connexion de démonstration** : `admin` / `stock2026` (administrateur). Autres rôles : `magasin` / `magasin2026`, `lecture` / `lecture2026`.

## Fonctions

Multi-sites, mouvements tracés (entrée, sortie, transfert, ajustement), prêts et retours de matériel, inventaires tournants avec classes ABC et comptage à l'aveugle, lots et péremptions (FEFO), étiquettes code-barres Code 128 imprimables, réapprovisionnement par délai fournisseur, commandes clients (préparation, expédition) et commandes d'achat (réception), analyse ABC / rotation / stock dormant, scan caméra et douchette, journal d'audit, rôles, import/export CSV, sauvegarde et restauration JSON, exports PDF réels, interface claire et sombre, responsive mobile et tablette.

Les données restent dans le navigateur (localStorage). Produit original ; code et design maison.

> Note : cette v26 est une refonte de l'interface et des fonctions sur la ligne de données ouverte. Le chiffrement du coffre introduit en v25 n'y figure pas ; la v25 reste disponible dans l'historique Git.
