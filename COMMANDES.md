# COMMANDES.md – TP CI/CD avec GitHub Actions


## Partie 1 : Préparation de l'environnemen
 `sudo apt update` | Met à jour la liste des paquets disponibles. |
 `sudo apt install -y curl ca-certificates` | Installe `curl` (téléchargement) et les certificats nécessaires aux connexions HTTPS. |
 `curl -fsSL https://deb.nodesource.com/setup_22.x \| sudo -E bash -` | Ajoute le dépôt NodeSource pour installer Node.js 22 LTS (compatible Express 5). |
 `sudo apt install -y nodejs` | Installe Node.js (npm est inclus avec le paquet NodeSource). |
 `sudo apt install -y git` | Installe Git s'il est absent. |
 `node --version` | Affiche la version de Node.js installée. |
 `npm --version` | Affiche la version de npm. |
 `git --version` | Affiche la version de Git. |
 `git config --global user.name "Prénom Nom"` | Définit le nom qui apparaîtra dans les commits. |
 `git config --global user.email "votre.email@exemple.com"` | Définit l'e-mail des commits (celui du compte GitHub). |
 `git config --global --list` | Affiche la configuration Git globale pour vérifier les réglages. |

---

## Partie 2 : Création de l'application Node.js

 `mkdir nodejs` | Crée le répertoire du projet. |
 `cd nodejs` | Se place dans ce répertoire. |
 `npm init -y` | Génère un `package.json` avec les valeurs par défaut. |
 `npm install express` | Installe Express ; crée `node_modules/` et `package-lock.json`. |
 `nano package.json` | Édite `package.json` : `main` et le script `start` pointent sur `server.js`. |
 `nano server.js` | Crée le serveur Express (route `/` qui renvoie « Hello World! », port 3000). |
 `nano .gitignore` | Crée le fichier qui exclut `node_modules`, `npm-debug.log` et `.env` du versionnement. |
 `npm start` | Démarre l'application (`node server.js`) ; test sur http://localhost:3000. |
 `Ctrl+C` | Arrête le serveur. |

---

## Partie 3 : Dépôt GitHub et publication

### Authentification par clé SSH

| Commande | Rôle |
|---|---|
| `ssh-keygen -t ed25519 -C "votre.email@exemple.com"` | Génère une paire de clés SSH (privée + publique). |
| `eval "$(ssh-agent -s)"` | Démarre l'agent SSH qui garde la clé en mémoire. |
| `ssh-add ~/.ssh/id_ed25519` | Ajoute la clé privée à l'agent. |
| `cat ~/.ssh/id_ed25519.pub` | Affiche la clé publique, à coller dans GitHub (Settings › SSH and GPG keys › New SSH key). |
| `ssh -T git@github.com` | Teste la connexion SSH ; réponse attendue : `Hi MarzoukiJihed! You've successfully authenticated...`. |

### Publication du projet

| Commande | Rôle |
|---|---|
| `git init` | Initialise un dépôt Git local. |
| `git status` | Affiche les fichiers suivis / non suivis (`node_modules` ne doit pas apparaître). |
| `git add .` | Ajoute tous les fichiers à l'index (zone de préparation du commit). |
| `git commit -m "init"` | Crée le premier commit. |
| `git branch -M main` | Renomme la branche courante en `main`. |
| `git remote add origin https://github.com/MarzoukiJihed/tp_ci_cd_git_action.git` | Déclare le dépôt distant `origin` (URL HTTPS). |
| `git remote set-url origin git@github.com:MarzoukiJihed/tp_ci_cd_git_action.git` | Remplace l'URL HTTPS par l'URL SSH (évite le mot de passe / token). |
| `git remote -v` | Affiche les dépôts distants configurés. |
| `git push -u origin main` | Envoie `main` sur GitHub et mémorise `origin/main` comme branche suivie. |

---

## Partie 4 : Premier workflow GitHub Actions

| Commande | Rôle |
|---|---|
| `mkdir -p .github/workflows` | Crée les dossiers `.github` et `workflows` (emplacement obligatoire des workflows). |
| `ls -a` | Liste les fichiers, y compris cachés (`.github`, `.git`, `.gitignore`). |
| `nano .github/workflows/cicd.yml` | Crée le workflow `CI/CD` avec `job-1` (checkout, `ls`, `echo`). |
| `git add .github/workflows/cicd.yml` | Ajoute le workflow à l'index. |
| `git commit -m "ci: add job-1"` | Commit du premier workflow. |
| `git push` | Envoie le commit ; GitHub lance l'exécution #1. |

---

## Partie 5 : Pipeline multi-jobs avec dépendances

| Commande | Rôle |
|---|---|
| `cat > .github/workflows/cicd.yml << 'EOF' ... EOF` | Réécrit le workflow complet : `job-1`, `job-2` et `job-3` (`needs: [job-1]`), `job-4` (`needs: [job-2, job-3]`). |
| `git add .github/workflows/cicd.yml` | Ajoute le workflow modifié à l'index. |
| `git commit -m "ci: add job-2, job-3 and job-4"` | Commit des jobs 2, 3 et 4. |
| `git push` | Envoie le commit ; GitHub lance l'exécution #2. |

Ordre d'exécution : `job-1` → (`job-2` et `job-3` en parallèle) → `job-4`.

---

## Partie 6 : Tester le pipeline (4 exécutions minimum)

### Exécution #3 : provoquer un échec

| Commande | Rôle |
|---|---|
| `sed -i '/job-3:/,/job-4:/ s/run: ls$/run: lss/' .github/workflows/cicd.yml` | Remplace `ls` par la commande inexistante `lss`, uniquement dans `job-3`. |
| `git diff` | Vérifie que seule la ligne de `job-3` a changé. |
| `git add .github/workflows/cicd.yml` | Ajoute le fichier modifié à l'index. |
| `git commit -m "test: break job-3"` | Commit de l'erreur volontaire. |
| `git push` | Envoie le commit ; exécution #3 : `job-3` en échec, `job-2` vert, `job-4` ignoré (skipped). |

Erreur relevée dans les logs de la step 2 de `job-3` : `lss: command not found`, code de sortie `127` (code du shell pour « commande introuvable »).

### Exécution #4 : correction

| Commande | Rôle |
|---|---|
| `sed -i '/job-3:/,/job-4:/ s/run: lss/run: ls/' .github/workflows/cicd.yml` | Remet la commande `ls` dans `job-3`. |
| `git diff` | Vérifie la correction. |
| `git add .github/workflows/cicd.yml` | Ajoute le fichier corrigé à l'index. |
| `git commit -m "fix"` | Commit de la correction. |
| `git push` | Envoie le commit ; exécution #4 entièrement verte. |
| `git log --oneline` | Affiche l'historique : `init`, `ci: add job-1`, `ci: add job-2, job-3 and job-4`, `test: break job-3`, `fix`. |

---

## Bonus : Pull Request et déclenchement manuel

| Commande | Rôle |
|---|---|
| `git checkout -b feature/message` | Crée et bascule sur la branche `feature/message`. |
| `nano server.js` | Modifie le message affiché par le serveur. |
 `git add server.js` | Ajoute le fichier modifié à l'index. |
 `git commit -m "feat: change message"` | Commit de la modification. |
 `git push -u origin feature/message` | Envoie la branche sur GitHub. |
 *(sur GitHub)* Pull Request vers `main` | Déclenche le pipeline sur l'événement `pull_request`. |
 `git checkout main` | Revient sur la branche `main`. |
 `nano .github/workflows/cicd.yml` | Ajoute `workflow_dispatch:` dans `on:` pour lancer le pipeline manuellement. |
 `git add .github/workflows/cicd.yml` | Ajoute le workflow modifié à l'index. |
 `git commit -m "ci: add workflow_dispatch"` | Commit du déclencheur manuel. |
 `git push` | Envoie le commit ; le bouton **Run workflow** apparaît dans l'onglet Actions. |

---

## Partie 7 : Livrables

 `nano COMMANDES.md` | Crée ce fichier (commandes et rôles). |
 `nano README.md` | Rédige les réponses aux 4 questions de synthèse. |
 `git add COMMANDES.md README.md` | Ajoute les deux fichiers à l'index. |
 `git commit -m "docs: add COMMANDES.md and README.md"` | Commit des livrables. |
 `git push`  Envoie les livrables sur GitHub. 
