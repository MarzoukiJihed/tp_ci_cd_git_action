# TP CI/CD avec GitHub Actions

Application Node.js (Express) avec deux pipelines GitHub Actions :

- `cicd.yml` : pipeline de 4 jobs avec dépendances (`job-1` → `job-2` / `job-3` → `job-4`).
- `docker.yml` : tests unitaires et d'intégration, puis build et publication de l'image sur Docker Hub.

## Structure du projet

```
.
├── .github/workflows/
│   ├── cicd.yml
│   └── docker.yml
├── src/
│   ├── app.js
│   └── greet.js
├── tests/
│   ├── unit/
│   └── integration/
├── Dockerfile
├── .dockerignore
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Lancer le projet

```bash
npm install
npm start          # démarre l'application sur le port 3000
npm test           # lance tous les tests
```

## Lancer avec Docker

```bash
docker build -t nodejs:1.0 .
docker run -d -p 3000:3000 --name nodejs-app nodejs:1.0
```

Routes disponibles : `/`, `/hello/:name`, `/health`.

---

## Questions de synthèse : TP 1 (GitHub Actions)

**1. Définissez les notions de workflow, job, step et runner.**

- **Workflow** : fichier YAML placé dans `.github/workflows/` qui décrit le pipeline.
- **Job** : ensemble de steps exécutées sur une même machine. Par défaut, les jobs s'exécutent en parallèle.
- **Step** : une étape d'un job, soit une action existante (`uses`), soit une commande shell (`run`).
- **Runner** : machine virtuelle neuve fournie par GitHub (ici `ubuntu-latest`) qui exécute un job.

**2. Quelle est la différence entre `uses` et `run` ?**

`uses` appelle une action réutilisable existante (par exemple `actions/checkout@v4`). `run` exécute directement une commande shell.

**3. À quoi sert `needs` ? Comment s'exécutent des jobs qui n'en déclarent pas ?**

`needs` indique qu'un job attend la réussite d'un ou plusieurs autres jobs : il définit l'ordre d'exécution. Les jobs sans `needs` démarrent tous en parallèle.

**4. Pourquoi déclencher le pipeline sur `pull_request` en plus de `push` ?**

Pour tester le code proposé avant qu'il soit fusionné dans `main`. Le statut des tests s'affiche dans la Pull Request et permet de détecter les erreurs avant l'intégration.

---

## Questions de synthèse : TP 2 (Tests et Docker Hub)

**1. Différence entre un test unitaire et un test d'intégration.**

Un test unitaire vérifie une fonction isolée, sans serveur ni réseau. Exemple : `greet('Ali')` renvoie `Hello Ali!`.
Un test d'intégration vérifie que plusieurs éléments fonctionnent ensemble. Exemple : `GET /hello/Docker` renvoie le code 200 et `Hello Docker!`.

**2. Pourquoi stocker le jeton Docker Hub dans un secret GitHub plutôt que dans le fichier YAML ?**

Le fichier YAML est versionné et visible dans le dépôt public : n'importe qui pourrait voler le jeton et publier à votre place. Un secret est chiffré, masqué (`***`) dans les logs et n'est pas transmis aux Pull Requests venant de forks.

**3. Pourquoi `build-and-push` dépend-il des deux jobs de tests ?**

Pour qu'une image ne soit construite et publiée que si tous les tests passent. Si un test échoue, `build-and-push` est ignoré et aucune image défectueuse n'arrive sur Docker Hub.

**4. Quel est l'intérêt de tagger l'image avec le SHA du commit en plus de `latest` ?**

`latest` change à chaque publication. Le SHA identifie de façon unique le commit : on sait exactement quel code contient l'image, et on peut revenir à une version précise en cas de problème.
