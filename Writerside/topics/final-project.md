# Projet Final : Déploiement d'une Application de Sondage "Cloud Native"

**Durée estimée :** une journée.

**Objectif Général :** Déployer une application web complète, composée de plusieurs microservices, sur un cluster Kubernetes local. Vous configurerez la communication, la persistance des données, la configuration externe et l'exposition au trafic externe.

**L'Application :**
Nous allons réutiliser une version de l'application de vote "Docker Example Voting App", mais en la déployant de manière "Kubernetes-native".
Elle se compose de 5 services :
1.  **`vote`** : Un front-end en Python où les utilisateurs peuvent voter.
2.  **`redis`** : Une base de données in-memory qui sert de file d'attente pour les votes.
3.  **`worker`** : Un service qui prend les votes dans Redis, les traite, et les stocke dans une base de données persistante.
4.  **`db`** : Une base de données PostgreSQL qui stocke les résultats finaux des votes.
5.  **`result`** : Un front-end en Node.js qui affiche les résultats des votes en temps réel.

**Scénario :** Votre équipe a développé cette application et l'a testée avec Docker Compose. Votre mission est de créer tous les manifestes Kubernetes nécessaires pour la déployer en production simulée, en respectant les bonnes pratiques Cloud Native.

---

### Prérequis

*   Un cluster Kubernetes local fonctionnel (Minikube, Docker Desktop, Kind...).
*   Un Ingress Controller installé sur votre cluster (ex: `minikube addons enable ingress`).
*   `kubectl` configuré et fonctionnel.
*   Les images Docker de l'application sont disponibles publiquement (nous utiliserons celles fournies par Docker Samples, pas besoin de construire d'images).

---

### Étapes du Projet (Plan de la journée)

<procedure title="Plan de travail suggéré">

1.  **Matinée : Le Cœur de l'Application (Back-end et Données)**
    *   [Étape 1] Déployer la base de données PostgreSQL.
    *   [Étape 2] Déployer la file d'attente Redis.
    *   [Étape 3] Déployer le Worker.

2.  **Après-midi : L'Interface Utilisateur et l'Exposition**
    *   [Étape 4] Déployer l'application de vote.
    *   [Étape 5] Déployer l'application de résultats.
    *   [Étape 6] Configurer l'Ingress pour l'accès externe.

3.  **Fin de journée : Tests et Validation**
    *   [Étape 7] Tester l'ensemble du flux de l'application.

</procedure>

---

### Instructions Détaillées

#### Étape 1 : Déployer la Base de Données PostgreSQL (`db`) - (Stateful)

1.  **Le Stockage :** Créez un `PersistentVolumeClaim` nommé `db-pvc` demandant `1Gi` de stockage.
2.  **La Sécurité :** Créez un `Secret` nommé `db-secret` contenant le mot de passe de PostgreSQL. La clé doit être `POSTGRES_PASSWORD` et la valeur de votre choix.
3.  **Le Déploiement :** Créez un `StatefulSet` nommé `db-ss`.
    *   1 réplique.
    *   Utilisez l'image `postgres:9.4`.
    *   Injectez le mot de passe depuis votre `Secret` en tant que variable d'environnement `POSTGRES_PASSWORD`.
    *   Montez votre PVC (`db-pvc`) dans `/var/lib/postgresql/data`.
4.  **Le Réseau :** Créez un `Service` de type `ClusterIP` nommé `db-svc` qui cible les Pods de votre StatefulSet sur le port `5432`.

#### Étape 2 : Déployer la File d'Attente Redis (`redis`) - (Semi-Stateful)

1.  **Le Déploiement :** Créez un `Deployment` nommé `redis-deploy`.
    *   1 réplique.
    *   Utilisez l'image `redis:alpine`.
2.  **Le Réseau :** Créez un `Service` de type `ClusterIP` nommé `redis-svc` qui cible les Pods Redis sur le port `6379`.

#### Étape 3 : Déployer le Worker

1.  **La Configuration :** Le worker n'a pas besoin de configuration externe complexe, il est déjà configuré pour trouver `redis-svc` et `db-svc`.
2.  **Le Déploiement :** Créez un `Deployment` nommé `worker-deploy`.
    *   1 réplique.
    *   Utilisez l'image `dockersamples/examplevotingapp_worker`.
    *   **Indice :** Ce service n'a pas besoin d'être exposé via un `Service`, car aucune autre application ne l'appelle directement. Il est un client de Redis et de PostgreSQL.

#### Étape 4 : Déployer l'Application de Vote (`vote`) - (Stateless)

1.  **Le Déploiement :** Créez un `Deployment` nommé `vote-deploy`.
    *   **2 répliques** pour la haute disponibilité.
    *   Utilisez l'image `dockersamples/examplevotingapp_vote:before`.
2.  **Le Réseau :** Créez un `Service` de type `ClusterIP` nommé `vote-svc` qui cible les Pods de vote sur le port `80`.

#### Étape 5 : Déployer l'Application de Résultats (`result`) - (Stateless)

1.  **Le Déploiement :** Créez un `Deployment` nommé `result-deploy`.
    *   1 réplique.
    *   Utilisez l'image `dockersamples/examplevotingapp_result:before`.
2.  **Le Réseau :** Créez un `Service` de type `ClusterIP` nommé `result-svc` qui cible les Pods de résultats sur le port `80`.

#### Étape 6 : Configurer l'Ingress

1.  **Les Règles :** Créez une ressource `Ingress` nommée `voting-app-ingress`.
2.  Définissez deux règles de routage basées sur le nom d'hôte :
    *   Les requêtes pour `vote.local` doivent être routées vers le service `vote-svc`.
    *   Les requêtes pour `result.local` doivent être routées vers le service `result-svc`.

#### Étape 7 : Tests et Validation

1.  **Configuration DNS locale :**
    *   Obtenez l'adresse IP de votre Ingress Controller (avec Minikube, c'est `minikube ip`).
    *   Modifiez votre fichier `hosts` local (`/etc/hosts` sur Linux/macOS, `C:\Windows\System32\drivers\etc\hosts` sur Windows) pour ajouter les lignes :
        ```
        <IP_DE_VOTRE_INGRESS> vote.local
        <IP_DE_VOTRE_INGRESS> result.local
        ```
2.  **Le Flux de Test :**
    *   Ouvrez votre navigateur et allez sur `http://vote.local`. Vous devriez voir l'interface de vote. Votez plusieurs fois.
    *   Ouvrez un autre onglet et allez sur `http://result.local`. Vous devriez voir les résultats de vos votes s'afficher et se mettre à jour.
3.  **Test de résilience (Bonus) :**
    *   Supprimez un des Pods de l'application de vote : `kubectl delete pod <nom_du_pod_vote>`.
    *   Rafraîchissez immédiatement la page `http://vote.local`. Vous ne devriez voir aucune interruption de service (ou une très brève) car le Deployment a recréé le Pod et le Service a routé le trafic vers la réplique saine.

---

### Livrables Attendus

Pour considérer le projet comme terminé, vous devriez avoir :
*   Un ou plusieurs fichiers de manifestes YAML contenant la définition de toutes les ressources Kubernetes créées (Secrets, PVC, StatefulSets, Deployments, Services, Ingress).
*   Une application de vote fonctionnelle et accessible via les URLs `vote.local` et `result.local`.

Ce projet est un exercice de synthèse qui vous forcera à manipuler la plupart des objets fondamentaux de Kubernetes dans un contexte réaliste et interdépendant. Bonne chance 