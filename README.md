# Mini-Projet DevOps : Industrialisation d'un Annuaire de Contacts

## Membres de l'équipe
- **ECHCHIKH Mohamed Abou Elkacem**

## Lien du dépôt GitHub
- **Dépôt GitHub :** https://github.com/kasem29/test_Devops
- **Image Docker (GHCR) :** `ghcr.io/kasem29/test_devops:latest`

## Captures d'écran

### 1. Succès du Pipeline CI/CD (Build, Test et Deploy en vert)
![Succès du Pipeline CI/CD](image-2.png)

### 2. Publication de l'image dans GitHub Container Registry (GHCR)
![Publication de l'image sur GHCR](image-3.png)

## Difficultés rencontrées et solutions apportées

1. **Échec du premier déclenchement du pipeline CI/CD (erreur de syntaxe YAML) :**
   - **Problème :** Lors du premier push sur la branche `main` (run `#1`), le workflow `.github/workflows/ci-cd.yml` a échoué à cause d'une erreur d'indentation dans le fichier YAML.
   - **Solution :** Vérification et correction de la structure et des indentations du fichier YAML, ce qui a permis l'exécution séquentielle et réussie des 3 étapes (`build`, `test` et `deploy`).

2. **Exigence des minuscules pour les noms d'images sur GHCR :**
   - **Problème :** Le nom du dépôt GitHub (`test_Devops`) contient une lettre majuscule, alors que Docker et GitHub Container Registry (GHCR) exigent des noms d'images entièrement en minuscules.
   - **Solution :** Conversion automatique de la variable d'environnement `GITHUB_REPOSITORY` en minuscules (`${GITHUB_REPOSITORY,,}`) dans les jobs `build` et `deploy` avant de construire et de récupérer l'image.

3. **Persistance du fichier `contacts.csv` via un volume Docker :**
   - **Problème :** Si le fichier `contacts.csv` n'existe pas sur la machine hôte au moment du montage du volume (`-v`), Docker crée un répertoire à la place du fichier, provoquant une erreur lors de la lecture/écriture par Flask.
   - **Solution :** Création préalable du fichier (`touch contacts.csv`) avant le démarrage du conteneur dans l'étape `deploy` et vérification de la présence du fichier en local avant `docker run`.

4. **Connexion au démon Docker sous Windows et synchronisation Git :**
   - **Problème :** Erreur de connexion à l'API Docker (`npipe:////./pipe/dockerDesktopLinuxEngine`) en local et rejet du `git push` suite à des modifications distantes sur GitHub (`MERGE_HEAD exists`).
   - **Solution :** Lancement du moteur Linux via Docker Desktop en local, et résolution de la synchronisation Git en annulant la fusion incomplète (`git merge --abort`) puis en réintégrant l'historique distant avec `git pull --rebase origin main`.