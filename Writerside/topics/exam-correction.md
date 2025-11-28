# Corrigé de l'Évaluation Finale

Cette correction est un outil pédagogique. L'objectif n'est pas seulement de vérifier vos réponses, mais de consolider votre compréhension des concepts et de la manière de les articuler.

### Partie 1 : Questions de Connaissances (QCM - 4 points)

1.  **Réponse correcte : c) Deployment**
    *   **Justification :** Un `Deployment` est spécifiquement conçu pour les applications stateless (`a` est incorrect car un Pod seul n'est pas résilient). Il gère nativement les mises à jour via une stratégie de rolling update pour éviter les interruptions de service, et peut être facilement mis à l'échelle. Un `StatefulSet` (`b`) est pour les applications avec état. Un `Service` (`d`) gère l'accès réseau, pas le cycle de vie des Pods.

2.  **Réponse correcte : b) En créant un Service de type `ClusterIP` pour le back-end et en l'appelant par son nom DNS.**
    *   **Justification :** Le `Service` de type `ClusterIP` fournit une adresse IP et un nom DNS stables à l'intérieur du cluster. C'est le mécanisme de découverte de service standard dans Kubernetes. Mettre une IP en dur (`c`) est une anti-pratique car les IP de Pods sont éphémères. Un `NodePort` (`a`) ou un `Ingress` (`d`) sont pour l'exposition externe, pas pour la communication interne de base.

3.  **Réponse correcte : c) Le stocker dans un `Secret` et le monter en tant que fichier dans un volume.**
    *   **Justification :** C'est la méthode qui offre le plus de sécurité. Les `Secrets` sont faits pour les données sensibles. Le montage en tant que fichier est préférable à l'injection en variable d'environnement pour éviter les fuites (via logs ou `printenv`). Les autres options (`a`, `b`, `d`) exposent le mot de passe en clair à différents niveaux, ce qui est une mauvaise pratique.

4.  **Réponse correcte : d) Exprimer une demande de stockage par une application, qui sera satisfaite par un `PersistentVolume`.**
    *   **Justification :** C'est la définition même du `PVC`. Il découple la demande de stockage (le besoin du développeur) de l'implémentation physique (le `PV`, géré par l'administrateur). `a` est la définition d'un PV. `b` est la définition d'une StorageClass. `c` est incorrect.

### Partie 2 : Questions Ouvertes (6 points)

1.  **Expliquez la différence fondamentale entre une image Docker et un conteneur Docker. Utilisez une analogie de votre choix.** (2 points)
    *   **Réponse attendue :**
        La différence fondamentale est celle entre un **modèle** et une **instance**.
        *   Une **image Docker** est un modèle statique, en lecture seule, une sorte de "plan" ou de "moule". Elle contient toutes les instructions, le code et les dépendances nécessaires pour créer un environnement d'exécution.
        *   Un **conteneur Docker** est une instance vivante et exécutable de cette image. C'est le "produit" fabriqué à partir du moule.
    *   **Analogie :** L'analogie la plus classique est celle de la **programmation orientée objet**. L'**image** est la **Classe** (la définition, le blueprint). Le **conteneur** est l'**Objet** (une instance concrète de cette classe, avec son propre état et cycle de vie). On peut créer de nombreux conteneurs (objets) à partir d'une seule image (classe).
    *   *(Note : D'autres analogies comme "Recette de cuisine vs Gâteau" ou "CD d'installation de logiciel vs Logiciel installé" sont également excellentes.)*

2.  **Décrivez la relation et le rôle respectif des objets Kubernetes `Deployment`, `ReplicaSet` et `Pod` lors d'une mise à jour d'application (rolling update).** (2 points)
    *   **Réponse attendue :**
        Ces trois objets forment une hiérarchie de contrôle.
        1.  **Le `Pod`** est l'unité d'exécution la plus simple, contenant l'application. Il est éphémère.
        2.  **Le `ReplicaSet`** est un contrôleur dont l'unique rôle est de garantir qu'un nombre défini de `Pods` identiques sont toujours en cours d'exécution.
        3.  **Le `Deployment`** est un contrôleur de plus haut niveau qui orchestre le cycle de vie des `ReplicaSets` pour permettre des mises à jour déclaratives.
    *   **Lors d'un rolling update :**
        *   Initialement, le `Deployment` gère un `ReplicaSet A` qui gère les `Pods` de la version 1.
        *   Quand l'image est mise à jour dans le `Deployment`, ce dernier crée un **nouveau `ReplicaSet B`** pour la version 2, avec un nombre de répliques initial à 0.
        *   Le `Deployment` orchestre ensuite une transition : il augmente progressivement le nombre de répliques du `ReplicaSet B` (créant des `Pods` v2) tout en diminuant symétriquement le nombre de répliques du `ReplicaSet A` (détruisant des `Pods` v1).
        *   À la fin, le `ReplicaSet B` gère tous les `Pods` (v2), et le `ReplicaSet A` est conservé avec 0 réplique pour permettre un rollback rapide.

3.  **Comparez Docker Swarm et Kubernetes sur deux critères : la simplicité de mise en œuvre et l'écosystème. Justifiez votre réponse.** (2 points)
    *   **Réponse attendue :**
        *   **Simplicité de mise en œuvre :** **Docker Swarm est largement plus simple**. Il est intégré nativement à Docker Engine, et un cluster peut être initialisé avec une seule commande (`docker swarm init`). Son architecture (manager/worker) et ses commandes (`docker service ...`) sont des extensions directes des concepts Docker, ce qui rend la courbe d'apprentissage très faible pour quelqu'un qui connaît déjà Docker. **Kubernetes**, à l'inverse, est beaucoup plus complexe à installer et à gérer, avec de nombreux composants distincts et une courbe d'apprentissage abrupte.
        *   **Écosystème :** **Kubernetes a un écosystème infiniment plus riche et vaste**. Étant le standard de l'industrie et un projet de la CNCF, il bénéficie d'une intégration avec tous les fournisseurs de cloud et d'une quantité phénoménale d'outils tiers (Helm, Prometheus, Istio, ArgoCD...). **Docker Swarm**, en comparaison, a un écosystème beaucoup plus restreint, principalement centré autour des outils fournis par Docker Inc.

### Partie 3 : Mise en Situation Pratique (10 points)

1.  **Décrivez tous les objets Kubernetes que vous créeriez pour répondre à ces besoins.** (5 points)
    *   **Réponse attendue (liste et rôles) :**
        1.  **`PersistentVolumeClaim` (PVC) pour MongoDB :** Pour demander un espace de stockage persistant pour les données de la base.
        2.  **`StatefulSet` pour MongoDB :** Pour déployer la base de données. Un `StatefulSet` est utilisé car une base de données est une application "stateful" qui nécessite une identité réseau et un stockage stables.
        3.  **`Service` (type ClusterIP) pour MongoDB :** Pour fournir un point d'accès réseau interne stable (`mongo-svc`) à la base de données, afin que le front-end puisse s'y connecter de manière fiable.
        4.  **`ConfigMap` pour le front-end :** Pour stocker l'URL de connexion à la base de données (`mongodb://mongo-svc:27017/blogdb`). Cela permet de découpler la configuration de l'application de son image.
        5.  **`Deployment` pour le front-end :** Pour déployer l'application Node.js. Un `Deployment` est parfait car c'est une application stateless qui a besoin d'être scalable et facilement mise à jour.
        6.  **`Service` (type ClusterIP ou NodePort) pour le front-end :** Pour exposer le front-end en interne, afin que l'Ingress puisse lui envoyer du trafic.
        7.  **`Ingress` :** Pour gérer le trafic externe et router les requêtes pour `blog.entreprise.com` vers le service du front-end. C'est la solution professionnelle pour l'exposition sur Internet.

2.  **Écrivez le manifeste YAML complet pour le déploiement de la base de données MongoDB.** (3 points)
    *   **Réponse attendue (un exemple valide) :**
    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: mongo-svc
    spec:
      type: ClusterIP
      clusterIP: None # Pour un service "headless", qui donne un DNS par Pod
      ports:
      - port: 27017
        targetPort: 27017
      selector:
        app: mongodb
    ---
    apiVersion: apps/v1
    kind: StatefulSet
    metadata:
      name: mongodb-ss
    spec:
      serviceName: "mongo-svc"
      replicas: 1
      selector:
        matchLabels:
          app: mongodb
      template:
        metadata:
          labels:
            app: mongodb
        spec:
          containers:
          - name: mongodb
            image: mongo:4.4
            ports:
            - containerPort: 27017
            volumeMounts:
            - name: mongo-data-volume
              mountPath: /data/db
      volumeClaimTemplates:
      - metadata:
          name: mongo-data-volume
        spec:
          accessModes: [ "ReadWriteOnce" ]
          resources:
            requests:
              storage: 5Gi # Taille du stockage demandée
    ```
    *(Note : L'utilisation d'un `volumeClaimTemplates` est la méthode canonique pour un StatefulSet. Un PVC séparé comme dans le TP du module 9 serait aussi acceptable pour une seule réplique.)*

3.  **Commandes `kubectl` pour la mise à jour.** (2 points)
    *   **Réponse attendue :**
        *   **Pour mettre à jour :**
        ```bash
        # Méthode impérative (la plus directe)
        kubectl set image deployment/frontend-deploy frontend-container=my-registry/blog-frontend:1.1

        # Ou, si on modifie le fichier YAML (méthode déclarative, recommandée)
        # kubectl apply -f frontend-deployment.yml
        ```
        *   **Pour vérifier le déroulement :**
        ```bash
        kubectl rollout status deployment/frontend-deploy
        ```
