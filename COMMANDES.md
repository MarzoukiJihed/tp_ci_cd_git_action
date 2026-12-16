# COMMANDES.md

Toutes les commandes que j'ai utilisées pendant les TP 1, 2, 5 et 6, dans l'ordre, avec ce qu'elles font.

Repères à remplacer par vos valeurs : `<USER_GITHUB>`, `<REPO>`, `<USER_DOCKERHUB>`, `<APP_URL>`, `<ORG_KEY>`, `<PROJECT_KEY>`.

---

# TP 1 : premier pipeline GitHub Actions

## Préparer la machine

| Commande | Ce qu'elle fait |
|---|---|
| `sudo apt update` | Met à jour la liste des paquets. |
| `curl -fsSL https://deb.nodesource.com/setup_22.x \| sudo -E bash -` | Ajoute le dépôt NodeSource pour avoir Node.js 22. |
| `sudo apt install -y nodejs git` | Installe Node.js (avec npm) et Git. |
| `node --version`, `npm --version`, `git --version` | Vérifient les versions installées. |
| `git config --global user.name "Prénom Nom"` | Définit mon nom pour les commits. |
| `git config --global user.email "mon.email@exemple.com"` | Définit mon e-mail pour les commits. |
| `git config --global --list` | Affiche la configuration pour vérifier. |

## Créer l'application

| Commande | Ce qu'elle fait |
|---|---|
| `mkdir nodejs` puis `cd nodejs` | Crée le dossier du projet et entre dedans. |
| `npm init -y` | Crée le `package.json`. |
| `npm install express` | Installe Express. |
| `nano server.js`, `nano .gitignore`, `nano package.json` | Écrit le serveur, le fichier d'exclusion Git et règle le script `start`. |
| `npm start` | Lance l'application sur le port 3000 (arrêt avec `Ctrl+C`). |

## Connexion à GitHub avec une clé SSH

| Commande | Ce qu'elle fait |
|---|---|
| `ssh-keygen -t ed25519 -C "mon.email@exemple.com"` | Génère une paire de clés SSH. |
| `eval "$(ssh-agent -s)"` | Démarre l'agent SSH. |
| `ssh-add ~/.ssh/id_ed25519` | Ajoute ma clé privée à l'agent. |
| `cat ~/.ssh/id_ed25519.pub` | Affiche la clé publique à coller dans GitHub (Settings, SSH and GPG keys). |
| `ssh -T git@github.com` | Teste la connexion à GitHub. |

## Publier le projet

| Commande | Ce qu'elle fait |
|---|---|
| `git init` | Crée le dépôt Git local. |
| `git status` | Montre l'état des fichiers (`node_modules` ne doit pas apparaître). |
| `git add .` | Prépare tous les fichiers pour le commit. |
| `git commit -m "init"` | Crée le premier commit. |
| `git branch -M main` | Renomme la branche en `main`. |
| `git remote add origin git@github.com:<USER_GITHUB>/<REPO>.git` | Relie le dépôt local au dépôt GitHub. |
| `git remote set-url origin git@github.com:<USER_GITHUB>/<REPO>.git` | Remplace l'URL HTTPS par l'URL SSH si besoin. |
| `git remote -v` | Affiche les dépôts distants. |
| `git push -u origin main` | Envoie `main` sur GitHub. |

## Le workflow cicd.yml

| Commande | Ce qu'elle fait |
|---|---|
| `mkdir -p .github/workflows` | Crée le dossier obligatoire des workflows. |
| `ls -a` | Liste les fichiers, y compris cachés. |
| `nano .github/workflows/cicd.yml` | Écrit le workflow (d'abord `job-1`, puis les 4 jobs). |
| `git add`, `git commit -m "ci: add job-1"`, `git push` | Publie le premier job : exécution #1. |
| `git commit -m "ci: add job-2, job-3 and job-4"` puis `git push` | Publie les 4 jobs : exécution #2. |
| `sed -i '/job-3:/,/job-4:/ s/run: ls$/run: lss/' .github/workflows/cicd.yml` | Casse volontairement `job-3` (commande `lss` inexistante). |
| `git diff` | Vérifie que seule cette ligne a changé. |
| `git commit -m "test: break job-3"` puis `git push` | Exécution #3 : `job-3` rouge, `job-4` ignoré. |
| `sed -i '/job-3:/,/job-4:/ s/run: lss/run: ls/' .github/workflows/cicd.yml` | Corrige `job-3`. |
| `git commit -m "fix"` puis `git push` | Exécution #4 : tout vert. |
| `git log --oneline` | Affiche l'historique des commits. |

---

# TP 2 : tests et Docker Hub

| Commande | Ce qu'elle fait |
|---|---|
| `git checkout main` puis `git pull origin main` | Revient sur `main` et récupère la dernière version. |
| `sudo apt install -y docker.io` | Installe Docker. |
| `sudo systemctl enable --now docker` | Démarre le service Docker. |
| `sudo usermod -aG docker $USER` puis `newgrp docker` | Permet d'utiliser Docker sans `sudo`. |
| `docker --version`, `docker info` | Vérifient que Docker répond. |
| `npm install --save-dev jest supertest` | Installe les outils de test. |
| `mkdir -p src tests/unit tests/integration` | Crée les dossiers du code et des tests. |
| `npm pkg set scripts.test="jest"` (et `test:unit`, `test:integration`) | Ajoute les scripts de test dans `package.json`. |
| `nano src/greet.js`, `src/app.js`, `server.js`, `tests/...` | Écrit la fonction, l'application, le démarrage et les tests. |
| `npm run test:unit` et `npm run test:integration` | Lancent les tests unitaires, puis d'intégration. |
| `npm test` | Lance tout (7 tests). |
| `git add .`, `git commit -m "test: add unit and integration tests"`, `git push` | Publie les tests. |
| `nano Dockerfile`, `nano .dockerignore` | Écrit le Dockerfile et la liste des fichiers à ignorer. |
| `docker build -t nodejs:1.0 .` | Construit l'image. |
| `docker images` | Liste les images et leur taille. |
| `docker run -d -p 3000:3000 --name nodejs-app nodejs:1.0` | Lance un conteneur en arrière-plan. |
| `curl http://localhost:3000/`, `/hello/Docker`, `/health` | Testent les trois routes. |
| `docker logs nodejs-app` | Affiche les logs du conteneur. |
| `docker stop nodejs-app` puis `docker rm nodejs-app` | Arrête puis supprime le conteneur. |
| `git add Dockerfile .dockerignore`, `git commit -m "docker: add Dockerfile"`, `git push` | Publie les fichiers Docker. |

## Secrets et workflow docker.yml

| Action ou commande | Ce qu'elle fait |
|---|---|
| Docker Hub : Account settings, Personal access tokens | Crée un jeton `github-actions` (Read & Write). |
| GitHub : Settings, Secrets and variables, Actions | Variable de dépôt `DOCKERHUB_USERNAME` et secret `DOCKERHUB_TOKEN`. |
| `nano .github/workflows/docker.yml` | Écrit le workflow `unit-tests`, `integration-tests`, `build-and-push`. |
| `git commit -m "ci: add tests and docker workflow"` puis `git push` | Publie le workflow : l'image part sur Docker Hub. |
| `docker login` | Me connecte à Docker Hub depuis le terminal. |
| `docker pull <USER_DOCKERHUB>/nodejs:latest` | Récupère l'image publiée par le pipeline. |
| `docker run -d -p 3000:3000 --name nodejs-app <USER_DOCKERHUB>/nodejs:latest` | Lance cette image. |

## Les exécutions de test

| Commande | Ce qu'elle fait |
|---|---|
| `sed -i 's/${name.trim()}/${name}/' src/greet.js` | Casse `greet()` volontairement. |
| `npm test` | Un test unitaire échoue. |
| `git commit -m "test: break greet"` puis `git push` | `unit-tests` rouge, rien n'est publié. |
| `sed -i 's/${name}/${name.trim()}/' src/greet.js` | Corrige `greet()`. |
| `git commit -m "fix"` puis `git push` | Tout vert, nouvelle image publiée. |
| `git checkout -b feature/hello-message` | Crée une branche pour la Pull Request. |
| `sed -i 's/Hello World!/Hello GitHub Actions!/' src/greet.js tests/unit/greet.test.js tests/integration/app.test.js` | Change le message dans le code et dans les tests. |
| `git commit -m "feat: new hello message"` puis `git push -u origin feature/hello-message` | Envoie la branche ; Pull Request puis merge sur GitHub. |
| `git checkout main` puis `git pull origin main` | Récupère le merge. |

---

# TP 5 : déploiement continu sur Render

## Configuration (dans les interfaces web)

| Où | Ce que j'ai fait |
|---|---|
| Render : New, Web Service, Existing Image | Service créé à partir de `docker.io/<USER_DOCKERHUB>/nodejs:latest`, instance Free. |
| Render : Settings | Health Check Path réglé sur `/health`, copie de l'URL du Deploy Hook. |
| GitHub : Settings, Environments, New environment | Environnement `production` créé. |
| Dans `production` : secret | `RENDER_DEPLOY_HOOK_URL` = l'URL du hook (jamais écrite ici : `https://api.render.com/deploy/srv-XXXX?key=XXXX`). |
| Dans `production` : variable | `APP_URL` = `<APP_URL>` (adresse publique de l'application). |

## Le job deploy et les exécutions

| Commande | Ce qu'elle fait |
|---|---|
| `git checkout main` puis `git pull origin main` | Repart de la dernière version de `main`. |
| `nano .github/workflows/docker.yml` | Ajoute le job `deploy` (appel du hook avec `curl`, puis smoke test sur `/health`). |
| `git commit -m "ci: add deploy job"` puis `git push` | Exécution A : les 4 jobs. |
| `sed` (même principe qu'au TP 2) puis `git commit -m "test: break greet"` et `git push` | Exécution B : tests rouges, `build-and-push` et `deploy` ignorés. |
| `git commit -m "fix"` puis `git push` | Exécution C : tout vert, nouveau déploiement. |
| `grep -rn "Hello" src tests` | Cherche où se trouve le message actuel. |
| `git checkout -b feature/render-message` | Crée la branche de la Pull Request. |
| `sed -i 's/Hello GitHub Actions!/Hello Render!/' src/greet.js tests/unit/greet.test.js tests/integration/app.test.js` | Change le message partout. |
| `git commit -m "feat: hello render"` puis `git push -u origin feature/render-message` | Envoie la branche. |
| Pull Request puis Merge sur GitHub | Exécution D (Pull Request : rien n'est déployé) puis E (merge : déploiement). |
| `curl <APP_URL>/` et `curl <APP_URL>/health` | Vérifient le message affiché et que l'application répond. |
| `docker stop $(docker ps -q)` | Arrête tous les conteneurs en cours. |

---

# TP 6 : qualité et sécurité avec SonarCloud et Snyk

## Préparation

| Commande | Ce qu'elle fait |
|---|---|
| `git checkout main` puis `git pull origin main` | Récupère la dernière version de `main`. |
| `git checkout -b feature/quality` | Crée la branche de travail du TP. |
| `npx jest --coverage` | Lance les tests et crée `coverage/lcov.info`, lu par SonarCloud. |
| `ls coverage` | Vérifie que le rapport existe. |
| `echo "coverage" >> .gitignore` | Ajoute le dossier `coverage` au `.gitignore`. |
| `git status` | Vérifie que `coverage/` n'apparaît pas. |

## Configuration (dans les interfaces web)

| Où | Ce que j'ai fait |
|---|---|
| sonarcloud.io | Connexion avec GitHub, organisation en plan Free (pas de carte bancaire), import du seul dépôt du TP. |
| SonarCloud : nouveau code | Choix de Previous version, puis attente de la première analyse de `main`. |
| SonarCloud : Project, Information | Relevé de la Project Key (`<PROJECT_KEY>`) et de l'Organization Key (`<ORG_KEY>`). |
| SonarCloud : Administration, Analysis Method | Désactivation de Automatic Analysis. |
| SonarCloud : My Account, Security | Génération d'un jeton, enregistré dans le secret GitHub `SONAR_TOKEN`. |
| snyk.io | Compte gratuit avec GitHub, activation de Snyk Code (Settings, Snyk Code). |
| Snyk : Account settings, Auth Token | Jeton enregistré dans le secret GitHub `SNYK_TOKEN`. |
| GitHub : Settings, Branches | Règle de protection de `main` : Pull Request obligatoire, contrôles `sonarcloud` et `snyk` obligatoires. |

## Fichiers et première Pull Request

| Commande | Ce qu'elle fait |
|---|---|
| `cat > sonar-project.properties << 'EOF' ... EOF` | Crée la configuration SonarCloud (organisation, clé du projet, dossiers, rapport lcov). |
| `cat > .github/workflows/quality.yml << 'EOF' ... EOF` | Crée le workflow : jobs `sonarcloud` et `snyk` en parallèle. |
| `git add .gitignore sonar-project.properties .github/workflows/quality.yml` | Prépare les fichiers. |
| `git commit -m "ci: add quality and security workflow"` | Crée le commit. |
| `git push -u origin feature/quality` | Envoie la branche ; j'ouvre la Pull Request vers `main`. |
| `npm install escape-html` | Installe la bibliothèque qui neutralise le HTML dans un texte. |
| `cat > src/app.js << 'EOF' ... EOF` | Réécrit `app.js` avec `escapeHtml(...)` dans la route `/hello/:name`. |
| `git commit -m "fix: escape user input in hello route"` puis `git push` | Corrige la faille XSS trouvée par Snyk Code : `snyk` repasse au vert. |

## Les exécutions de test

| Commande | Ce qu'elle fait |
|---|---|
| `cat > src/app.js << 'EOF' ... EOF` (avec une route `/calc` qui utilise `eval`) | Ajoute volontairement un code dangereux. |
| `git commit -m "test: add unsafe route"` puis `git push` | Snyk Code signale l'injection de code, le Quality Gate est rouge, le merge est bloqué. |
| `cat > src/app.js << 'EOF' ... EOF` (sans `/calc`) | Retire la route dangereuse. |
| `npm install lodash@4.17.15` | Installe une version de lodash connue pour ses vulnérabilités. |
| `git add src/app.js package.json package-lock.json` | Prépare les fichiers modifiés. |
| `git commit -m "test: add vulnerable dependency"` puis `git push` | SonarCloud vert, Snyk Open Source rouge avec la liste des CVE. |
| `npm uninstall lodash` | Retire la dépendance vulnérable. |
| `git commit -m "fix: remove vulnerable dependency"` puis `git push` | Tout vert, le merge est possible. |
| Merge pull request sur GitHub | Fusionne dans `main` : analyse de `main` et déploiement. |
| `git checkout main` puis `git pull origin main` | Récupère le merge en local. |
| `curl <APP_URL>/health` | Vérifie que l'application en ligne répond toujours. |

## Rendu final (la branche main est protégée)

| Commande | Ce qu'elle fait |
|---|---|
| `git checkout -b docs/final` | Crée une branche pour les fichiers de rendu. |
| `git add README.md COMMANDES.md` | Prépare les deux fichiers. |
| `git commit -m "docs: update README and COMMANDES"` | Crée le commit. |
| `git push -u origin docs/final` | Envoie la branche ; Pull Request puis merge sur GitHub. |
