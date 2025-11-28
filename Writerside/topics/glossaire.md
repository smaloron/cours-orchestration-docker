# Annexes : Glossaire et Évaluation Finale

Nous sommes au bout de la route de l'apprentissage guidé, mais au tout début de votre parcours en tant que praticien autonome. Pour vous aider à consolider vos connaissances et à vous préparer pour vos futures évaluations et entretiens, cette dernière section vous propose deux outils essentiels :

1.  **Un Glossaire complet** : Pour ne plus jamais hésiter sur un terme technique. C'est votre dictionnaire de poche du Cloud Native.
2.  **Une Évaluation Finale** : Un examen blanc conçu pour simuler les questions et les mises en situation que vous pourriez rencontrer lors de votre passage du titre de Concepteur Développeur d'Application.

Prenez le temps de vous approprier ces outils. Ils sont le sceau final de votre formation.

---

## Glossaire des Termes Clés

<procedure title="Termes et Définitions">

*   **Chart (Helm)**
    Un paquet applicatif pour Kubernetes. C'est un ensemble de fichiers décrivant une application et ses ressources (Deployments, Services, etc.) sous forme de modèles, rendant son installation et sa gestion plus simples.

*   **Cluster**
    Un ensemble de machines (nœuds) qui travaillent ensemble. Dans le contexte de l'orchestration, c'est l'ensemble des ressources de calcul sur lesquelles vos conteneurs sont déployés.

*   **ClusterIP**
    Le type de Service Kubernetes par défaut. Il fournit une adresse IP interne et stable, accessible uniquement depuis l'intérieur du cluster. Idéal pour la communication entre microservices.

*   **ConfigMap**
    Un objet Kubernetes utilisé pour stocker des données de configuration non sensibles (fichiers de configuration, variables, etc.) sous forme de paires clé-valeur. Permet de découpler la configuration de l'image de l'application.

*   **Conteneur**
    Une unité logicielle standardisée qui embarque le code d'une application et toutes ses dépendances. Il s'exécute de manière isolée de l'environnement hôte. C'est le "gâteau" cuisiné à partir de la recette (l'image).

*   **Control Plane (Plan de Contrôle)**
    Le "cerveau" d'un cluster Kubernetes. Il est composé de l'API Server, etcd, du Scheduler et des Controller Managers. Il prend toutes les décisions de gestion du cluster.

*   **Deployment**
    L'objet Kubernetes standard pour déployer et gérer des applications stateless. Il gère des ReplicaSets pour assurer le nombre désiré de répliques et orchestre les mises à jour (rolling updates) et les rollbacks.

*   **Dockerfile**
    Un fichier texte qui contient une liste d'instructions pour construire une image Docker. C'est la "recette" de l'application.

*   **Docker Compose**
    Un outil pour définir et exécuter des applications Docker multi-conteneurs. Utilise un fichier YAML pour configurer les services, réseaux et volumes d'une application pour un déploiement local.

*   **etcd**
    La base de données clé-valeur, distribuée et fiable, qui sert de "source de vérité" pour un cluster Kubernetes. Elle stocke l'état désiré de toutes les ressources.

*   **Helm**
    Le gestionnaire de paquets pour Kubernetes. Il simplifie le déploiement et la gestion d'applications complexes grâce à son système de "Charts".

*   **Image (Docker)**
    Un modèle en lecture seule, composé de plusieurs couches, qui contient tout le nécessaire pour exécuter une application (code, dépendances, bibliothèques, etc.).

*   **Ingress**
    Un objet API de Kubernetes qui gère l'accès externe aux services d'un cluster, généralement via HTTP/HTTPS. Il agit comme un routeur intelligent, distribuant le trafic en fonction du nom d'hôte ou du chemin d'URL. Il nécessite un Ingress Controller pour fonctionner.

*   **Kubelet**
    L'agent qui s'exécute sur chaque nœud d'un cluster Kubernetes. Il s'assure que les conteneurs décrits dans les Pods assignés à son nœud sont en cours d'exécution et en bonne santé.

*   **Kubectl**
    L'outil en ligne de commande (CLI) pour interagir avec l'API Server d'un cluster Kubernetes. C'est votre principal outil pour gérer le cluster.

*   **Labels**
    Des étiquettes (paires clé-valeur) attachées aux objets Kubernetes (comme les Pods). Elles sont utilisées par les Selectors pour identifier et regrouper des objets.

*   **Node (Nœud)**
    Une machine (physique ou virtuelle) qui fait partie d'un cluster Kubernetes. On distingue les nœuds du Control Plane (Masters) et les nœuds de travail (Workers).

*   **NodePort**
    Un type de Service Kubernetes qui expose une application sur un port statique sur l'adresse IP de chaque nœud du cluster. Utile pour le développement ou les démos.

*   **Observabilité**
    La capacité à mesurer et comprendre l'état interne d'un système à partir de ses sorties externes. Elle repose sur trois piliers : les logs, les métriques et les traces.

*   **Orchestration**
    L'automatisation du déploiement, de la mise à l'échelle, de la gestion et du cycle de vie de conteneurs sur un cluster de machines.

*   **PersistentVolume (PV)**
    Un morceau de stockage dans le cluster, provisionné par un administrateur ou dynamiquement. Il représente une ressource physique (disque cloud, NFS...).

*   **PersistentVolumeClaim (PVC)**
    Une demande de stockage faite par un utilisateur. Kubernetes lie un PVC à un PV compatible. Le Pod consomme le PVC.

*   **Pod**
    La plus petite unité de déploiement dans Kubernetes. Un Pod est une "gousse" qui contient un ou plusieurs conteneurs, partageant le même réseau et le même stockage. Il est éphémère.

*   **ReplicaSet**
    Un contrôleur Kubernetes dont le but est de garantir qu'un nombre spécifié de répliques de Pods sont en cours d'exécution à tout moment. Il est principalement géré par les Deployments.

*   **Secret**
    Similaire à une ConfigMap, mais destiné au stockage de données sensibles (mots de passe, tokens, clés TLS). Les données sont stockées encodées en Base64.

*   **Selector**
    Un filtre basé sur des labels, utilisé par les objets Kubernetes (comme les Services ou les Deployments) pour identifier les Pods qu'ils doivent gérer ou cibler.

*   **Service**
    Un objet Kubernetes qui définit un point d'accès réseau stable et logique à un groupe de Pods. Il agit comme un load-balancer interne et permet la découverte de services.

*   **StatefulSet**
    Un contrôleur Kubernetes pour les applications stateful (ex: bases de données). Il fournit des garanties d'identité réseau et de stockage stables et uniques pour chaque réplique.

*   **StorageClass**
    Un objet qui décrit une "classe" de stockage. Il permet le provisionnement dynamique de PersistentVolumes.

*   **Volume**
    Un répertoire accessible aux conteneurs d'un Pod, dont la durée de vie est liée à celle du Pod lui-même.

</procedure>

---

## Évaluation Finale (Type Examen Blanc)

**Instructions :** Prenez le temps de répondre à ces questions dans un document séparé. Essayez de le faire sans consulter le support de cours dans un premier temps. L'objectif est de simuler des conditions d'examen pour évaluer votre niveau de maîtrise. Le corrigé sera fourni à la demande.

### Partie 1 : Questions de Connaissances (QCM - 4 points)

1.  **Vous devez déployer une application web stateless qui nécessite d'être mise à jour fréquemment sans interruption de service. Quel objet Kubernetes est le plus approprié ?**
    a) Pod
    b) StatefulSet
    c) Deployment
    d) Service

2.  **Votre Pod front-end doit communiquer avec votre Pod back-end. Le Pod back-end est répliqué et son adresse IP peut changer. Comment garantir une communication fiable ?**
    a) En créant un Service de type `NodePort` pour le back-end.
    b) En créant un Service de type `ClusterIP` pour le back-end et en l'appelant par son nom DNS.
    c) En regardant l'IP du Pod back-end avec `kubectl get pods -o wide` et en la mettant en dur dans le front-end.
    d) En créant un Ingress.

3.  **Le mot de passe de votre base de données doit être fourni à votre application. Quelle est la méthode la plus sécurisée ?**
    a) Le mettre dans une variable d'environnement dans le `Dockerfile`.
    b) Le stocker dans une `ConfigMap` et l'injecter en variable d'environnement.
    c) Le stocker dans un `Secret` et le monter en tant que fichier dans un volume.
    d) Le passer en argument de la commande de démarrage du conteneur.

4.  **Quelle est la fonction principale d'un `PersistentVolumeClaim` (PVC) ?**
    a) Décrire un disque physique disponible pour le cluster.
    b) Définir une classe de stockage pour le provisionnement dynamique.
    c) Créer directement un conteneur avec des données persistantes.
    d) Exprimer une demande de stockage par une application, qui sera satisfaite par un `PersistentVolume`.

### Partie 2 : Questions Ouvertes (6 points)

1.  **Expliquez la différence fondamentale entre une image Docker et un conteneur Docker. Utilisez une analogie de votre choix.** (2 points)
2.  **Décrivez la relation et le rôle respectif des objets Kubernetes `Deployment`, `ReplicaSet` et `Pod` lors d'une mise à jour d'application (rolling update).** (2 points)
3.  **Comparez Docker Swarm et Kubernetes sur deux critères : la simplicité de mise en œuvre et l'écosystème. Justifiez votre réponse.** (2 points)

### Partie 3 : Mise en Situation Pratique (10 points)

Vous êtes chargé de déployer une nouvelle application de blog sur le cluster Kubernetes de votre entreprise. L'application est composée de deux parties :
*   Un **front-end** en Node.js (image `my-registry/blog-frontend:1.0`) qui écoute sur le port 3000.
*   Une **base de données** MongoDB (image `mongo:4.4`) qui écoute sur le port 27017.

**Contraintes :**
*   Le front-end doit être accessible depuis Internet via l'URL `blog.entreprise.com`.
*   Les données de la base de données doivent être persistantes.
*   L'application front-end a besoin de l'URL de connexion à la base de données. Cette URL est `mongodb://mongo-svc:27017/blogdb`. Elle ne doit pas être dans l'image.
*   Le front-end doit pouvoir être mis à l'échelle à 3 répliques.

**Votre mission :**

1.  **Décrivez tous les objets Kubernetes que vous créeriez pour répondre à ces besoins.** Listez-les et expliquez brièvement le rôle de chacun dans cette architecture. (5 points)
2.  **Écrivez le manifeste YAML complet pour le déploiement de la base de données MongoDB.** (Vous devrez imaginer les objets nécessaires pour un déploiement stateful et persistant). (3 points)
3.  **Vous venez de pousser une nouvelle image `my-registry/blog-frontend:1.1`. Quelle commande `kubectl` utiliseriez-vous pour mettre à jour le déploiement du front-end ? Et quelle commande pour vérifier que la mise à jour se déroule bien ?** (2 points)

Bonne chance ! La correction suivra.