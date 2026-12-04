# Projet DevOps — API de gestion de tâches

![CI/CD](https://github.com/SamuelBABAKA/devops-projet/actions/workflows/ci-cd.yml/badge.svg)

## Membres du binôme

- **BABAKA Samuel** — [SamuelBABAKA](https://github.com/SamuelBABAKA)
- **NGALA Christivie** — [chefmobu](https://github.com/chefmobu)

## Présentation du projet

Ce projet consiste à mettre en place une chaîne d'intégration
et de déploiement continus (CI/CD) pour une API de gestion
de tâches développée avec Node.js et Express.

Les objectifs sont :

- Automatiser les vérifications de qualité du code.
- Exécuter automatiquement les tests.
- Garantir une couverture minimale de 80 % des lignes.
- Automatiser les déploiements en staging et en production.
- Sécuriser les modifications grâce aux Pull Requests.
- Gérer les releases et les incidents de production.
- Automatiser la surveillance des dépendances.

## Technologies utilisées

- Node.js 22 et 24
- Express
- npm
- ESLint
- Node.js Test Runner
- Git et GitHub
- GitHub Actions
- GitHub Codespaces
- Runner auto-hébergé
- Dependabot

## Démarrer l'application

Prérequis : Node.js 22 ou supérieur.

```bash
npm ci
npm run lint
npm test
npm run test:coverage
npm start
```

L'application est accessible sur http://localhost:3000.

## Routes de l'API

| Route | Rôle | Réponses |
|---|---|---|
| GET / | Message et version déployée | 200 |
| GET /health | État de l'application | 200 |
| GET /tasks | Liste des tâches | 200 |
| GET /tasks?done=true | Liste des tâches terminées | 200 |
| GET /tasks?done=false | Liste des tâches non terminées | 200 |
| POST /tasks | Création d'une tâche | 201, 400 |
| GET /tasks/:id | Lecture d'une tâche | 200, 404 |
| PATCH /tasks/:id | Modification de l'état d'une tâche | 200, 400, 404 |
| DELETE /tasks/:id | Suppression d'une tâche | 204, 404 |
| GET /stats | Statistiques des tâches | 200 |

Les tâches sont conservées en mémoire. La liste est donc
réinitialisée à chaque redémarrage de l'application.

Chaque tâche possède une priorité, dont la valeur par défaut
est "normale".

La version affichée par GET / provient de la variable
d'environnement APP_VERSION.

## Exemples d'utilisation

Créer une tâche :

```bash
curl -s -X POST localhost:3000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Préparer la démo","priority":"haute"}'
```

Afficher les tâches :

```bash
curl -s localhost:3000/tasks
```

Marquer une tâche comme terminée :

```bash
curl -s -X PATCH localhost:3000/tasks/1 \
  -H 'Content-Type: application/json' \
  -d '{"done":true}'
```

Afficher les statistiques :

```bash
curl -s localhost:3000/stats
```

Supprimer une tâche :

```bash
curl -s -X DELETE localhost:3000/tasks/1 \
  -o /dev/null -w '%{http_code}\n'
```

## Pipeline CI/CD

Le workflow principal est défini dans :

`.github/workflows/ci-cd.yml`

Il se déclenche lors des Pull Requests et des push sur main.

```mermaid
flowchart TD
    A[Push ou Pull Request] --> B[CI Node.js 22]
    A --> C[CI Node.js 24]
    B --> D{CI réussie}
    C --> D
    D -->|Non| E[Pipeline bloqué]
    D -->|Oui| F{Push sur main}
    F -->|Non| G[Fin des contrôles PR]
    F -->|Oui| H[Déploiement staging]
    H --> I[Smoke tests staging]
    I --> J[Approbation manuelle]
    J --> K[Déploiement production]
    K --> L[Smoke tests production]
    L --> M[Release automatique]
```

### Intégration continue : CI

La CI s'exécute en parallèle sur Node.js 22 et 24.

Elle effectue les opérations suivantes :

1. Récupération du code source.
2. Installation de Node.js.
3. Installation des dépendances avec npm ci.
4. Vérification du code avec ESLint.
5. Exécution des tests automatisés.
6. Vérification du seuil de couverture de 80 %.
7. Construction de l'artefact app.zip sur Node.js 24 uniquement.
8. Publication de l'artefact avec une rétention de 7 jours.

Si une vérification échoue, la CI bloque la fusion.

### Déploiement en staging

Le job deploy-staging est exécuté automatiquement après
une intégration continue réussie sur main.

L'application est déployée sur le runner auto-hébergé,
sur le port 3001.

Les smoke tests vérifient :

- La disponibilité de GET /health.
- La correspondance de la version avec le commit déployé.
- La création d'une tâche avec POST /tasks et le statut HTTP 201.
- La lecture de cette tâche avec GET /tasks/1.
- L'actualisation des statistiques après un ajout de tâche.

### Déploiement en production

Le job deploy-production dépend du succès du staging.

Une approbation manuelle par l'autre membre du binôme
est obligatoire avant le déploiement.

L'option Prevent self-review interdit à la personne ayant
déclenché le déploiement de l'approuver elle-même.

L'application est déployée sur le port 3002.

Les smoke tests de production restent en lecture seule
afin de ne pas créer de données fictives.

### Releases automatiques

Après chaque déploiement réussi en production, le job release
crée automatiquement une release GitHub.

Le format utilisé est :

`v1.0.<github.run_number>`

Chaque release est associée au commit déployé et permet
d'identifier une version utilisable pour un rollback.

## Environnements

| Environnement | Port | Répertoire | Déploiement |
|---|---|---|---|
| Développement | 3000 | Dépôt local | Manuel |
| Staging | 3001 | /tmp/devops-projet/staging | Automatique |
| Production | 3002 | /tmp/devops-projet/production | Après approbation |

Le runner auto-hébergé est installé dans un GitHub Codespace.

Ce Codespace doit rester actif pour permettre l'exécution
des jobs de déploiement.

## Règles de collaboration

La branche main est protégée.

Les règles appliquées sont :

- Aucun push direct sur main.
- Une issue pour chaque mission ou livraison.
- Une branche dédiée pour chaque modification.
- Une Pull Request avant chaque fusion.
- Au moins une approbation par l'autre membre du binôme.
- Réussite obligatoire des checks ci (22) et ci (24).
- Fermeture des issues avec la syntaxe Closes #numero.
- Approbation de la production par l'autre membre.

Les modifications sont intégrées uniquement après validation
des contrôles et de la revue de code.

## Tests et couverture

Les tests sont exécutés avec le moteur de tests de Node.js.

```bash
npm run test:coverage
```

Le script utilisé est :

```bash
node --test --experimental-test-coverage --test-coverage-lines=80
```

Résultats obtenus lors de la validation de M4 :

| Indicateur | Résultat |
|---|---|
| Tests exécutés | 17 |
| Tests réussis | 17 |
| Tests échoués | 0 |
| Couverture des lignes | 100 % |
| Couverture des branches | 100 % |
| Couverture des fonctions | 100 % |
| Seuil minimal obligatoire | 80 % |

Un test de non-régression vérifie notamment que les statistiques
restent à jour après la création d'une tâche.

## Gestion des dépendances

Dependabot est configuré dans :

`.github/dependabot.yml`

Il vérifie chaque semaine :

- Les dépendances npm.
- Les versions des GitHub Actions.

Les Pull Requests générées par Dependabot sont soumises
aux mêmes contrôles CI et règles de protection que les autres.

## Gestion des incidents et rollback

Le workflow de rollback est défini dans :

`.github/workflows/rollback.yml`

Il permet de redéployer une ancienne version identifiée
par une release GitHub.

La procédure de gestion d'un incident est la suivante :

1. Identifier et reproduire le dysfonctionnement.
2. Ouvrir une issue d'incident.
3. Identifier la dernière release fonctionnelle.
4. Déclencher le workflow de rollback.
5. Faire approuver le déploiement par l'autre membre.
6. Vérifier le retour à un fonctionnement normal.
7. Corriger la branche main avec une Pull Request.
8. Ajouter un test de non-régression.
9. Rédiger un post-mortem.

### Incident rencontré

Une mise en cache des statistiques a provoqué un défaut
d'actualisation après la création d'une tâche.

| Événement | Information |
|---|---|
| Date | 3 décembre 2026 |
| Version défectueuse | v1.0.21 |
| Version de rollback | v1.0.19 |
| Détection | 17:59:46 (heure de Paris) |
| Rétablissement | 18:06:31 (heure de Paris) |
| Temps de rétablissement | 6 minutes et 45 secondes |
| Correction définitive | Revert du code défectueux |
| Prévention | Test de non-régression et smoke test des statistiques |

L'incident et son post-mortem sont documentés dans l'issue #26.

## Organisation du dépôt

```text
devops-projet/
├── .github/
│   ├── workflows/
│   │   ├── ci-cd.yml
│   │   └── rollback.yml
│   └── dependabot.yml
├── src/
│   ├── app.js
│   ├── server.js
│   └── tasks.js
├── test/
│   └── app.test.js
├── eslint.config.js
├── package.json
├── package-lock.json
└── README.md
```

## Liens utiles

- [Pipeline CI/CD](https://github.com/SamuelBABAKA/devops-projet/actions)
- [Pull Requests](https://github.com/SamuelBABAKA/devops-projet/pulls)
- [Issues](https://github.com/SamuelBABAKA/devops-projet/issues)
- [Releases](https://github.com/SamuelBABAKA/devops-projet/releases)
- [Post-mortem de l'incident](https://github.com/SamuelBABAKA/devops-projet/issues/26)
- [Dependabot](https://github.com/SamuelBABAKA/devops-projet/network/updates)
