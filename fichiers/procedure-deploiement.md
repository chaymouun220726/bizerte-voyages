# Procédure de déploiement — Bizerte Voyages

Prérequis : Git, VS Code avec Live Server, navigateur, compte GitHub et accès Internet (CDN Bootstrap).

1. Ouvrir Atelier4-bizerte-voyages dans VS Code et lancer index.html avec Live Server.
2. Dans le terminal du dossier, exécuter `git init -b main`, `git add .`, `git commit -m "Site Bootstrap responsive"`.
3. Sur GitHub, créer un dépôt public `bizerte-voyages` sans README.
4. Exécuter `git remote add origin https://github.com/VOTRE-LOGIN/bizerte-voyages.git` (remplacer VOTRE-LOGIN), puis `git push -u origin main`.
5. Dans Settings > Pages, choisir Deploy from a branch, main, / (root), puis Save.
6. Vérifier le déploiement dans Actions et ouvrir l’adresse affichée dans Pages.
7. Appliquer la checklist sur le site public. Pour corriger : `git add .`, `git commit -m "Correction"`, `git push` puis retester.
8. Retour arrière : `git log --oneline`, `git revert IDENTIFIANT_DU_COMMIT` (commit problématique), puis `git push`. Vérifier Actions et retester.

Liens à compléter après publication :
- Dépôt : https://github.com/VOTRE-LOGIN/bizerte-voyages
- Site : https://VOTRE-LOGIN.github.io/bizerte-voyages/

Note : le formulaire valide la saisie localement ; aucun serveur de traitement n’est configuré.
