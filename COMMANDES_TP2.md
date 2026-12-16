# COMMANDES_TP2.md – TP CI/CD GitHub Actions : tests et Docker Hub

Ce fichier liste chaque nouvelle commande utilisée dans le TP « Tests et Docker Hub », avec son rôle.

Valeurs à remplacer par les vôtres :
- `<USER_GITHUB>` : nom d'utilisateur GitHub
- `<REPO>` : nom du dépôt GitHub
- `<USER_DOCKERHUB>` : identifiant Docker Hub (en minuscules)

---

## Partie 1 : Préparation de l'environnement

| Commande | Rôle |
|---|---|
| `cd ~/nodejs` | Se place dans le projet du TP précédent. |
| `git checkout main` | Bascule sur la branche `main`. |
| `git pull origin main` | Récupère la dernière version de `main` depuis GitHub. |
| `sudo apt install -y docker.io` | Installe Docker sur Ubuntu. |
| `sudo systemctl enable --now docker` | Active et démarre le service Docker (daemon). |
| `sudo usermod -aG docker $USER` | Autorise l'utilisateur à lancer `docker` sans `sudo`. |
| `newgrp docker` | Applique le nouveau groupe dans le terminal courant. |
| `docker --version` | Affiche la version de Docker. |
| `docker info` | Vérifie que le daemon Docker répond. |
| `npm install` | Installe les dépendances du projet. |
| `npm start` | Démarre l'application (arrêt avec `Ctrl+C`). |

---

## Partie 2 : Tests unitaires et tests d'intégration

| Commande | Rôle |
|---|---|
| `npm install --save-dev jest supertest` | Installe Jest (framework de test) et Supertest (requêtes HTTP) en dépendances de développement. |
| `mkdir -p src tests/unit tests/integration` | Crée l'arborescence du code et des tests. |
| `npm pkg set scripts.test="jest"` | Ajoute le script `npm test` dans `package.json`. |
| `npm pkg set scripts.test:unit="jest tests/unit"` | Ajoute le script des tests unitaires. |
| `npm pkg set scripts.test:integration="jest tests/integration"` | Ajoute le script des tests d'intégration. |
| `cat package.json` | Affiche `package.json` pour vérifier les scripts. |
| `cat > src/greet.js << 'EOF' ... EOF` | Crée la fonction métier `greet()`. |
| `cat > src/app.js << 'EOF' ... EOF` | Crée l'application Express (routes `/`, `/hello/:name`, `/health`) sans la démarrer. |
| `cat > server.js << 'EOF' ... EOF` | Réécrit `server.js` : il ne fait que démarrer l'application. |
| `cat > tests/unit/greet.test.js << 'EOF' ... EOF` | Crée les 3 tests unitaires de `greet()`. |
| `cat > tests/integration/app.test.js << 'EOF' ... EOF` | Crée les 4 tests d'intégration des routes HTTP. |
| `npm run test:unit` | Lance uniquement les tests unitaires. |
| `npm run test:integration` | Lance uniquement les tests d'intégration. |
| `npm test` | Lance tous les tests (attendu : 2 suites, 7 tests réussis). |
| `git add .` | Ajoute tous les fichiers modifiés à l'index. |
| `git commit -m "test: add unit and integration tests"` | Commit des tests. |
| `git push` | Envoie le commit sur GitHub. |

---

## Partie 3 : Dockerfile, build et run en local

| Commande | Rôle |
|---|---|
| `cat > Dockerfile << 'EOF' ... EOF` | Crée le Dockerfile (image `node:22-alpine`, `npm ci --omit=dev`, port 3000). |
| `cat > .dockerignore << 'EOF' ... EOF` | Exclut `node_modules`, `.git`, `.github`, `tests` et `.env` du contexte de build. |
| `docker build -t nodejs:1.0 .` | Construit l'image `nodejs` avec le tag `1.0`. |
| `docker images` | Liste les images locales et leur taille. |
| `docker run -d -p 3000:3000 --name nodejs-app nodejs:1.0` | Lance le conteneur en arrière-plan et publie le port 3000. |
| `curl http://localhost:3000/` | Teste la route `/`. |
| `curl http://localhost:3000/hello/Docker` | Teste la route `/hello/:name` (attendu : `Hello Docker!`). |
| `curl http://localhost:3000/health` | Teste la route `/health` (attendu : `{"status":"ok"}`). |
| `docker logs nodejs-app` | Affiche les logs du conteneur. |
| `docker stop nodejs-app` | Arrête le conteneur. |
| `docker rm nodejs-app` | Supprime le conteneur. |
| `git add Dockerfile .dockerignore` | Ajoute les fichiers Docker à l'index. |
| `git commit -m "docker: add Dockerfile"` | Commit du Dockerfile. |
| `git push` | Envoie le commit sur GitHub. |

---

## Partie 4 : Secrets Docker Hub dans GitHub (interface web)

Aucune commande. Étapes réalisées :

1. Docker Hub : **Account settings › Personal access tokens › Generate new token** (nom `github-actions`, permissions Read & Write).
2. GitHub, dépôt : **Settings › Secrets and variables › Actions**.
3. Onglet **Variables** › **New repository variable** : `DOCKERHUB_USERNAME`.
4. Onglet **Secrets** › **New repository secret** : `DOCKERHUB_TOKEN`.

Point d'attention : la variable doit être une **Repository variable**. Une variable créée dans un *Environment* n'est pas lue par `${{ vars.DOCKERHUB_USERNAME }}` et provoque l'erreur `Username required`.

---

## Partie 5 : Workflow Tests & Docker

| Commande | Rôle |
|---|---|
| `cat > .github/workflows/docker.yml << 'EOF' ... EOF` | Crée le second workflow : `unit-tests` et `integration-tests` en parallèle, puis `build-and-push` (`needs` + `if: github.event_name == 'push'`). |
| `git add .github/workflows/docker.yml` | Ajoute le workflow à l'index. |
| `git commit -m "ci: add tests and docker workflow"` | Commit du workflow. |
| `git push` | Envoie le commit ; GitHub lance l'exécution #1. |

---

## Partie 6 : Tester le pipeline

### Exécution #1 : vérifier la publication

| Commande | Rôle |
|---|---|
| `docker rmi nodejs:1.0` | Supprime l'image locale. |
| `docker login` | Se connecte à Docker Hub depuis le terminal. |
| `docker pull <USER_DOCKERHUB>/nodejs:latest` | Récupère l'image publiée par le pipeline. |
| `docker run -d -p 3000:3000 --name nodejs-app <USER_DOCKERHUB>/nodejs:latest` | Lance l'image publiée. |
| `curl http://localhost:3000/hello/Hub` | Teste l'image (attendu : `Hello Hub!`). |
| `docker stop nodejs-app` | Arrête le conteneur. |
| `docker rm nodejs-app` | Supprime le conteneur. |

### Exécution #2 : provoquer un échec

| Commande | Rôle |
|---|---|
| `sed -i 's/${name.trim()}/${name}/' src/greet.js` | Casse volontairement `greet()` (supprime le `trim()`). |
| `git diff` | Vérifie la modification. |
| `npm test` | Lance les tests : un seul test unitaire échoue. |
| `git add src/greet.js` | Ajoute le fichier à l'index. |
| `git commit -m "test: break greet"` | Commit de l'erreur volontaire. |
| `git push` | Envoie le commit : `unit-tests` en échec, `build-and-push` ignoré, aucune image publiée. |

### Exécution #3 : corriger

| Commande | Rôle |
|---|---|
| `sed -i 's/${name}/${name.trim()}/' src/greet.js` | Remet le `trim()`. |
| `git diff` | Vérifie la correction. |
| `npm test` | Vérifie que tous les tests repassent. |
| `git add src/greet.js` | Ajoute le fichier à l'index. |
| `git commit -m "fix"` | Commit de la correction. |
| `git push` | Envoie le commit : pipeline vert, nouveau tag SHA sur Docker Hub. |

### Exécutions #4 et #5 : Pull Request puis merge

| Commande | Rôle |
|---|---|
| `git checkout -b feature/hello-message` | Crée et bascule sur une nouvelle branche. |
| `sed -i 's/Hello World!/Hello GitHub Actions!/' src/greet.js tests/unit/greet.test.js tests/integration/app.test.js` | Change le message dans le code et dans les tests concernés. |
| `git diff --stat` | Résume les fichiers modifiés. |
| `npm test` | Vérifie que les tests passent. |
| `git add .` | Ajoute les modifications à l'index. |
| `git commit -m "feat: new hello message"` | Commit de la fonctionnalité. |
| `git push -u origin feature/hello-message` | Envoie la branche sur GitHub. |
| *(sur GitHub)* **Compare & pull request** › **Create pull request** | Ouvre la PR : exécution #4 sur `pull_request` (tests verts, `build-and-push` ignoré). |
| *(sur GitHub)* **Merge pull request** | Fusionne la PR : exécution #5 sur `push`, publication de l'image. |
| `git checkout main` | Revient sur `main`. |
| `git pull origin main` | Récupère le merge en local. |
| `git log --oneline` | Affiche l'historique des commits. |

---

## Bonus (optionnel)

| Action | Rôle |
|---|---|
| Ajouter le job `docker-test` dans `docker.yml` | Construit l'image, lance un conteneur et vérifie `/health` avec `curl --fail` avant toute publication. |
| `build-and-push` : `needs: [docker-test]` | La publication dépend désormais aussi du test de l'image. |
| Badge dans `README.md` : `![Tests & Docker](https://github.com/<USER_GITHUB>/<REPO>/actions/workflows/docker.yml/badge.svg)` | Affiche l'état du workflow dans le README. |

---

## Partie 7 : Livrables

| Commande | Rôle |
|---|---|
| `nano COMMANDES.md` | Complète la liste des commandes. |
| `nano README.md` | Rédige les réponses aux 4 questions de synthèse. |
| `git add COMMANDES.md README.md` | Ajoute les livrables à l'index. |
| `git commit -m "docs: update COMMANDES.md and README.md"` | Commit des livrables. |
| `git push` | Envoie les livrables sur GitHub. |
