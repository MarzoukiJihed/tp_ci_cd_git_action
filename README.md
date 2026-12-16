# TP CI/CD avec GitHub Actions

Ce dépôt regroupe quatre TP faits à la suite sur la même petite application Node.js (Express).

1. TP 1 : un premier pipeline GitHub Actions avec 4 jobs qui dépendent les uns des autres.
2. TP 2 : des tests automatiques (Jest et Supertest), un Dockerfile, et la publication de l'image sur Docker Hub.
3. TP 5 : le déploiement automatique de l'image sur Render, avec un test de vérification après la mise en ligne.
4. TP 6 : l'analyse automatique de la qualité (SonarCloud) et de la sécurité (Snyk) de chaque Pull Request.

## Ce que contient le dépôt

- `.github/workflows/cicd.yml` : le pipeline à 4 jobs du TP 1.
- `.github/workflows/docker.yml` : tests, build, push sur Docker Hub, puis déploiement (TP 2 et 5).
- `.github/workflows/quality.yml` : analyses SonarCloud et Snyk (TP 6).
- `src/app.js` et `src/greet.js` : les routes Express et la fonction qui fabrique le message.
- `tests/unit` et `tests/integration` : les tests Jest et Supertest.
- `server.js` : démarre l'application.
- `Dockerfile` et `.dockerignore` : l'image Docker.
- `sonar-project.properties` : la configuration de SonarCloud.
- `COMMANDES.md` : toutes les commandes utilisées.

## Lancer l'application

Installer avec `npm install`, démarrer avec `npm start` (port 3000), lancer les tests avec `npm test`. Avec Docker : `docker build -t nodejs:1.0 .` puis `docker run -d -p 3000:3000 --name nodejs-app nodejs:1.0`.

Routes : `/`, `/hello/:name` et `/health`.

## Comment fonctionnent les pipelines

Sur une Pull Request vers `main`, trois workflows se lancent :

- `CI/CD` : les 4 jobs du TP 1.
- `Tests & Docker` : tests unitaires et d'intégration en parallèle. Le build, le push et le déploiement sont ignorés, car on ne publie pas du code qui n'est pas encore fusionné.
- `Qualité & Sécurité` : SonarCloud (qualité) et Snyk (sécurité) en parallèle.

La branche `main` est protégée : on ne peut fusionner qu'avec une Pull Request dont les contrôles `sonarcloud` et `snyk` sont verts. Après la fusion, le workflow `Tests & Docker` construit l'image, la publie sur Docker Hub, puis la déploie sur Render et vérifie que `/health` répond.

---

## Questions de synthèse du TP 1

**1. Workflow, job, step et runner, c'est quoi ?**

Un workflow est un fichier YAML rangé dans `.github/workflows/` qui décrit tout le pipeline. Il contient des jobs. Un job est un groupe d'étapes exécutées sur la même machine, et par défaut les jobs partent en parallèle. Une step est une étape d'un job : soit une action déjà écrite, soit une commande. Le runner est la machine virtuelle que GitHub prépare pour exécuter un job (ici `ubuntu-latest`). Elle est neuve à chaque fois.

**2. Quelle différence entre `uses` et `run` ?**

`uses` appelle une action toute faite, par exemple `actions/checkout@v4` pour récupérer le code. `run` lance directement une commande, comme `ls` ou `npm test`.

**3. À quoi sert `needs` ?**

`needs` dit qu'un job doit attendre que d'autres jobs aient réussi avant de démarrer. C'est lui qui fixe l'ordre. Les jobs qui n'ont pas de `needs` démarrent tous en même temps.

**4. Pourquoi lancer aussi le pipeline sur `pull_request` ?**

Pour tester les changements avant de les fusionner dans `main`. Le résultat apparaît directement dans la Pull Request, donc on voit si le code casse quelque chose avant le merge.

---

## Questions de synthèse du TP 2

**1. Test unitaire et test d'intégration**

Un test unitaire vérifie une seule fonction, sans serveur ni réseau. Par exemple : `greet('Ali')` doit renvoyer `Hello Ali!`. Un test d'intégration vérifie que plusieurs morceaux marchent ensemble. Par exemple : une vraie requête `GET /hello/Docker` doit répondre 200 avec `Hello Docker!`.

**2. Pourquoi mettre le jeton Docker Hub dans un secret ?**

Le fichier YAML est dans le dépôt, qui est public. N'importe qui pourrait lire le jeton et publier des images à ma place. Un secret GitHub est stocké chiffré et il est remplacé par `***` dans les logs.

**3. Pourquoi `build-and-push` dépend des deux jobs de tests ?**

Pour ne publier une image que si tous les tests passent. Quand j'ai cassé la fonction `greet` volontairement, un test a échoué, `build-and-push` a été ignoré et rien n'est parti sur Docker Hub.

**4. Pourquoi ajouter le SHA du commit en plus de `latest` ?**

`latest` change à chaque publication, donc on ne sait plus quelle version on a. Le SHA correspond à un commit précis : on sait exactement quel code est dans l'image, et on peut revenir à une version donnée si besoin.

---

## Questions de synthèse du TP 5

**1. Livraison continue et déploiement continu**

Dans les deux cas le code est testé et prêt automatiquement. En livraison continue, il faut une validation humaine avant la mise en ligne. En déploiement continu, chaque version qui passe les tests est mise en ligne toute seule, sans personne qui clique.

**2. À quoi sert le smoke test ? Et s'il échoue ?**

C'est un test rapide fait après le déploiement : on interroge `/health` pour vérifier que l'application répond vraiment. S'il échoue, le job `deploy` devient rouge, ce qui prévient qu'il y a un problème avec la version en ligne.

**3. Pourquoi `deploy` dépend de `build-and-push` et ignore les Pull Requests ?**

Il faut d'abord que l'image soit publiée avant de pouvoir la déployer. Et une Pull Request, c'est du code qui n'est pas encore validé : on le teste, mais on ne le met pas en ligne. Seul ce qui est fusionné dans `main` est déployé.

**4. Pour ma plateforme (Render)**

- Comment elle récupère la nouvelle version : le job `deploy` appelle une URL spéciale de Render (le deploy hook). Render télécharge alors l'image `latest` sur Docker Hub et redémarre le service.
- Comment GitHub Actions s'authentifie : la clé est contenue dans l'URL du hook. Elle est stockée comme secret dans l'environnement `production`, jamais écrite dans le code.
- Limite de l'offre gratuite : le service s'endort après environ 15 minutes sans visite, donc la première requête suivante est lente (jusqu'à une minute).

---

## Questions de synthèse du TP 6

**1. Analyse de qualité et analyse de sécurité**

L'analyse de qualité regarde si le code est propre et fiable : bugs, code compliqué ou dupliqué, part du code couverte par les tests. Exemple du TP : SonarCloud a donné 100 % de couverture sur le nouveau code et refusé la route `/calc`, dont le code n'était pas testé. L'analyse de sécurité cherche ce qu'un attaquant pourrait exploiter. Exemple du TP : Snyk Code a trouvé une faille XSS dans la route `/hello/:name`, que j'ai corrigée avec `escape-html`, puis une injection de code avec `eval`. Snyk Open Source a listé les vulnérabilités de `lodash@4.17.15`.

**2. Qu'est-ce qu'un Quality Gate ? Pourquoi sur le nouveau code ?**

Un Quality Gate est une liste de conditions que le code doit respecter (pas de nouvelle faille, assez de couverture, peu de duplication). Le résultat est simple : réussi ou échoué, et ça peut bloquer la fusion. Il s'applique au nouveau code pour que chacun soit responsable de ce qu'il ajoute, sans être bloqué par les anciens défauts du projet. Chez moi, SonarCloud affichait des problèmes de sécurité déjà présents dans `main`, et ça n'a pas empêché une Pull Request propre de passer.

**3. Snyk Open Source et Snyk Code**

Snyk Open Source regarde les dépendances du projet (`package.json`) et les compare à une base de vulnérabilités connues. C'est lui qui a repéré `lodash`. Snyk Code analyse le code que j'ai écrit moi-même, sans l'exécuter, pour y trouver des failles comme le XSS ou `eval`.

**4. Pourquoi analyser sur `pull_request` et pas seulement après la fusion ?**

Parce qu'après la fusion, il est trop tard : le code est déjà dans `main`, et dans mon cas il est aussitôt publié et déployé. Avec l'analyse sur la Pull Request et la protection de `main`, un code vulnérable ou mal testé est bloqué avant d'arriver en production. Je les lance aussi sur `push` pour garder une analyse de référence de `main`.
