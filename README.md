# Stova — gestion de stock IT

- **Accueil (landing multi-cibles)** : https://mjdsisd-prog.github.io/toto/
- **Application (démo)** : https://mjdsisd-prog.github.io/toto/app/ (démo) — connexion `admin` / `stock2026`

La landing présente le produit selon le profil du visiteur (DSI, parc, PME, ESN), chaque cible avec son propre design. Le bouton « Ouvrir la démo » mène à l'application.

## L'application (v26)

Gestion de stock informatique mono-fichier, sans serveur ni dépendance : tout tient dans `app/index.html`.

Multi-sites, mouvements tracés (entrée, sortie, transfert, ajustement), prêts et retours de matériel, inventaires tournants avec classes ABC et comptage à l'aveugle, lots et péremptions (FEFO), étiquettes code-barres Code 128 imprimables, réapprovisionnement par délai fournisseur, commandes clients et commandes d'achat, analyse ABC / rotation / stock dormant, scan caméra et douchette, journal d'audit, rôles, import/export CSV, sauvegarde et restauration JSON, exports PDF réels, interface claire et sombre, responsive mobile et tablette.

Autres rôles de démonstration : `magasin` / `magasin2026`, `lecture` / `lecture2026`. Les données restent dans le navigateur. Produit original ; code et design maison. La v25 (coffre chiffré) reste dans l'historique Git.
