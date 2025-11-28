# Conclusion et Ressources Complémentaires

Nous voici au terme de notre parcours. Si vous êtes arrivé jusqu'ici, vous pouvez être fier du chemin parcouru. Vous avez navigué des eaux calmes de Docker aux courants puissants de Kubernetes, en passant par l'archipel pragmatique de Swarm. Vous détenez désormais bien plus que des connaissances techniques ; vous avez acquis une compréhension profonde des principes qui régissent le déploiement des applications modernes.

Le voyage d'un Concepteur Développeur d'Application ne s'arrête jamais. Les technologies évoluent, les outils se perfectionnent, mais les fondations que vous avez bâties ici – l'isolation, l'orchestration, la scalabilité, la résilience, la gestion de la configuration et des secrets – sont pérennes. Elles constituent le socle sur lequel vous continuerez à construire votre expertise.

Considérez ce support comme votre camp de base. Revenez-y lorsque vous avez un doute. Mais surtout, utilisez les projets et les pistes que nous avons explorés comme des tremplins pour vos propres explorations. La meilleure façon d'apprendre est de construire.

## La Boîte à Outils du Développeur Cloud Native (Aide-mémoire)

Voici un résumé des commandes les plus utiles que nous avons vues. Gardez-le à portée de main !

### Docker & Docker Compose : Les Essentiels

```bash
# Construire une image à partir d'un Dockerfile
docker build -t mon-image:1.0 .

# Lancer un conteneur
docker run -d -p 8080:80 --name mon-app mon-image:1.0

# Lister les conteneurs en cours d'exécution
docker ps

# Lister tous les conteneurs (même arrêtés)
docker ps -a

# Voir les logs d'un conteneur
docker logs mon-app

# Se connecter au shell d'un conteneur
docker exec -it mon-app sh

# Démarrer/arrêter tous les services d'une application
docker-compose up -d
docker-compose down -v # -v pour supprimer les volumes
```

### Docker Swarm : L'Orchestration Simplifiée

```bash
# Initialiser un cluster Swarm
docker swarm init --advertise-addr <IP_MANAGER>

# Obtenir le token pour joindre un worker
docker swarm join-token worker

# Lister les nœuds du cluster
docker node ls

# Déployer un service
docker service create --name web --replicas 3 -p 8080:80 nginx

# Lister les services
docker service ls

# Lister les tâches (conteneurs) d'un service
docker service ps web

# Mettre à l'échelle un service
docker service scale web=5

# Mettre à jour l'image d'un service
docker service update --image nginx:latest web

# Déployer une application complète (stack)
docker stack deploy -c docker-compose.yml ma-stack

# Lister les services d'une stack
docker stack services ma-stack

# Supprimer une stack
docker stack rm ma-stack
```

### Kubernetes : Les Commandes `kubectl` Indispensables

La syntaxe de base : `kubectl <verbe> <ressource> [nom] [options]`

#### Inspection (Voir l'état du cluster)

```bash
# Lister les nœuds
kubectl get nodes

# Lister les Pods dans le namespace courant
kubectl get pods

# Lister les Pods avec plus d'informations (IP, Nœud)
kubectl get pods -o wide

# Lister les Pods avec des labels spécifiques
kubectl get pods -l app=mon-app

# Lister tous les objets (Deployments, Services, etc.)
kubectl get all

# Obtenir des informations détaillées sur un objet (très utile pour le debug)
kubectl describe pod <nom-du-pod>
kubectl describe service <nom-du-service>

# Voir les logs d'un Pod
kubectl logs <nom-du-pod>

# Suivre les logs en direct
kubectl logs -f <nom-du-pod>
```

#### Création & Gestion

```bash
# Appliquer un ou plusieurs manifestes YAML
kubectl apply -f mon-fichier.yml

# Supprimer les ressources définies dans un fichier
kubectl delete -f mon-fichier.yml

# Supprimer un objet spécifique par son nom
kubectl delete deployment mon-deployment
```

#### Débogage

```bash
# Exécuter une commande dans un Pod (ouvrir un shell)
kubectl exec -it <nom-du-pod> -- sh

# Créer un tunnel réseau de votre machine locale vers un Pod
# (utile pour accéder à une BDD ou une API non exposée)
kubectl port-forward pod/<nom-du-pod> 8080:5432
```

#### Gestion des Déploiements

```bash
# Voir l'état d'un déploiement en cours
kubectl rollout status deployment/<nom-du-deployment>

# Voir l'historique des révisions d'un déploiement
kubectl rollout history deployment/<nom-du-deployment>

# Revenir à la version précédente
kubectl rollout undo deployment/<nom-du-deployment>
```

---

## Corrigé Complet des Auto-évaluations

Voici les réponses à toutes les questions des sections d'auto-évaluation de chaque module.

### Module 1 : Les Fondations de la Conteneurisation Moderne
1.  **c)** Un conteneur est une instance en cours d'exécution, une image est un modèle en lecture seule.
2.  **b)** Utiliser un bind mount.
3.  **b)** Pour fournir une meilleure isolation réseau et bénéficier de la résolution de noms de conteneurs (DNS).
4.  **Réponse ouverte :** Le fichier `docker-compose.yml` est la "partition" qui décrit tous les services (musiciens) et comment ils doivent jouer ensemble. Docker Compose est le "chef d'orchestre" qui lit cette partition et donne le signal (`docker-compose up`) pour que tout le monde démarre de manière coordonnée.
5.  **Réponse ouverte :** Le `worker` de l'application de vote est un bon exemple. Il doit lire les votes depuis `Redis` (sur le réseau `front-tier`) et écrire les résultats dans la `base de données` (sur le réseau `back-tier`). Il sert de pont entre les deux réseaux isolés.

### Module 2 : Introduction à l'Orchestration et à Docker Swarm
1.  **b)** Il gère les applications sur un cluster de plusieurs machines, offrant scalabilité et haute disponibilité.
2.  **b)** Exécuter les conteneurs (tâches) qui lui sont assignés par un manager.
3.  **b)** L'état désiré pour le service "web" est maintenant d'avoir 5 tâches (conteneurs) en cours d'exécution.
4.  **Réponse ouverte :** Un système de surveillance de sécurité. Si une caméra tombe en panne (le conteneur plante), le système central le détecte et bascule automatiquement sur une caméra de secours ou envoie un technicien (l'orchestrateur redémarre le conteneur) sans intervention manuelle de l'opérateur.
5.  **Réponse ouverte :** Pour assurer la haute disponibilité du Control Plane. Si le manager unique (le "Leader") tombe en panne, le cluster devient ingérable. Avec plusieurs managers, si le Leader tombe, les autres managers élisent un nouveau Leader et le cluster continue de fonctionner.

### Module 3 : Déploiement et Gestion avec Docker Swarm
1.  **b)** `up` fonctionne sur une seule machine, `deploy` orchestre les services sur un cluster Swarm.
2.  **c)** Un équilibreur de charge interne qui rend un service accessible via le même port sur n'importe quel nœud du cluster.
3.  **b)** `docker service update --image ... --update-parallelism 2 --update-delay 5s my-service`.
4.  **Réponse ouverte :** Elle permet de mettre à jour une application sans causer d'interruption de service pour les utilisateurs finaux. En remplaçant les instances progressivement, on garantit que le service reste toujours disponible.
5.  **Réponse ouverte :** La question était pour Kubernetes, mais pour Swarm avec un parallélisme de 2 : Swarm arrêtera jusqu'à 2 anciennes tâches et démarrera jusqu'à 2 nouvelles tâches à la fois, en respectant les délais, pour maintenir la disponibilité.

### Module 4 : Réseaux, Secrets et Persistance dans Swarm
1.  **b)** Il permet une communication multi-nœuds et inclut la découverte de services par DNS.
2.  **c)** Dans le fichier `/run/secrets/api_key` sur un système de fichiers en mémoire.
3.  **b)** `running (unhealthy)` puis la tâche sera remplacée.
4.  **Réponse ouverte :** `docker config` est pour les données de configuration non sensibles (noms de fichiers, messages, paramètres) qui peuvent être lues par quiconque. `docker secret` est pour les données sensibles (mots de passe, tokens, clés API) qui sont chiffrées au repos et en transit, et dont l'accès est restreint.
5.  **Réponse ouverte :** 1. Consulter les logs du conteneur (`docker service logs ...`). 2. Vérifier que la commande du `HEALTHCHECK` est correcte. 3. Se connecter au conteneur (`docker exec`) et exécuter manuellement la commande de healthcheck pour voir son erreur. 4. S'assurer que les dépendances (comme la BDD) sont accessibles.

### Module 5 : Introduction à Kubernetes et à son Architecture
1.  **d)** etcd.
2.  **b)** `kubectl get nodes`.
3.  **c)** Le Kubelet.
4.  **Réponse ouverte :** Le Scheduler est le "planificateur" : il décide sur quel nœud un Pod doit aller mais ne fait rien d'autre. Le Kubelet est l'"exécutant" sur le nœud : il reçoit l'ordre de l'API Server (suite à la décision du Scheduler) et est responsable de démarrer et de surveiller le conteneur sur sa machine.
5.  **Réponse ouverte :** L'API Server agit comme un gardien centralisé. Cela permet de valider, d'authentifier, d'autoriser et d'auditer toutes les actions dans le cluster. Sans ce point de contrôle unique, la sécurité et la cohérence du cluster seraient impossibles à garantir.

### Module 6 : Objets Fondamentaux de Kubernetes : Pods et Deployments
1.  **b)** Un Deployment gère un ou plusieurs ReplicaSets, qui gèrent plusieurs Pods.
2.  **b)** Non, car un Pod est éphémère et ne sera pas redémarré automatiquement en cas de défaillance.
3.  **c)** `kubectl rollout status deployment/api-server`.
4.  **Réponse ouverte :** C'est le "modèle" ou la "recette" du Pod que le contrôleur (Deployment/ReplicaSet) doit créer. Il contient toutes les spécifications du Pod (conteneurs, images, ports, volumes...) qui seront utilisées pour chaque nouvelle réplique.
5.  **Réponse ouverte :** Le ReplicaSet qui gère ce Pod va immédiatement détecter qu'il manque une réplique pour atteindre l'état désiré (3). Il va donc utiliser son `template` pour demander à l'API Server de créer un nouveau Pod pour remplacer celui qui a été supprimé.

### Module 7 : Exposition des Applications avec Kubernetes : Services
1.  **b)** Le Service met à jour automatiquement sa liste de points de terminaison (endpoints) pour inclure la nouvelle IP du Pod et supprimer l'ancienne.
2.  **d)** `ClusterIP`.
3.  **c)** Un `selector` dans le Service qui correspond aux `labels` des Pods.
4.  **Réponse ouverte :** `port` est le port sur lequel le Service écoute à l'intérieur du cluster. `targetPort` est le port du conteneur cible vers lequel le Service doit rediriger le trafic. Ils peuvent être identiques ou différents.
5.  **Réponse ouverte :** Il expose un port (souvent élevé et aléatoire) sur *toutes* les machines du cluster, ce qui peut poser des problèmes de sécurité et n'est pas pratique pour les utilisateurs finaux. De plus, il ne permet pas de gérer le routage par nom d'hôte ou le SSL.

### Module 8 : Gestion des Configurations et des Secrets dans Kubernetes
1.  **b)** Pour découpler les données de configuration de l'image du conteneur, permettant des modifications sans reconstruction.
2.  **c)** Encodées en Base64.
3.  **b)** Créer une seule ConfigMap avec 5 clés (une pour chaque fichier) et la monter en tant que volume.
4.  **Réponse ouverte :** Les variables d'environnement peuvent plus facilement fuiter dans des logs d'erreurs, des crash dumps ou être inspectées par d'autres processus dans le conteneur. Les fichiers montés depuis un secret peuvent avoir des permissions de système de fichiers plus restrictives et ne sont pas chargés dans l'environnement du processus.
5.  **Réponse ouverte :** Par défaut, les Pods existants ne verront pas le changement (sauf pour les volumes, qui sont mis à jour dynamiquement, mais l'application doit les relire). La pratique standard est de déclencher un redéploiement (`kubectl rollout restart deployment/...`) pour que les nouveaux Pods soient créés avec la configuration à jour.

### Module 9 : Persistance des Données et Applications Stateful dans Kubernetes
1.  **b)** Il est une demande de stockage faite par un utilisateur ou une application.
2.  **b)** Un StatefulSet fournit une identité réseau et de stockage stable et unique à chaque Pod.
3.  **c)** La création automatique d'un PersistentVolume par une StorageClass en réponse à un PersistentVolumeClaim.
4.  **Réponse ouverte :** Un développeur crée un PVC qui demande du stockage et spécifie une StorageClass. La StorageClass, qui agit comme une recette, sait comment parler à un fournisseur de stockage (cloud, NFS...) pour créer dynamiquement un PV qui correspond exactement aux besoins du PVC. Kubernetes lie ensuite ce nouveau PV au PVC.
5.  **Réponse ouverte :** C'est crucial pour les systèmes distribués qui ont une notion de "quorum" ou de "master/replica". Par exemple, une réplique doit attendre que le maître (`pod-0`) soit entièrement démarré et sain avant de tenter de le rejoindre. L'ordre garantit que le cluster de la base de données s'initialise de manière propre et prévisible.

### Module 10 : Bonnes Pratiques, Observabilité et Écosystème Kubernetes
1.  **c)** L'Ingress Controller est le routeur, et la ressource Ingress contient les règles de routage.
2.  **b)** Collecter des métriques numériques (CPU, RAM, requêtes/sec) au fil du temps.
3.  **b)** Helm.
4.  **Réponse ouverte :** Helm est un système complet de "packaging" et de "templating" pour gérer des applications complexes comme des paquets logiciels. Kustomize est un outil plus simple, sans templating, qui permet de superposer des "patchs" sur une base de manifestes YAML pour les adapter à différents environnements.
5.  **Réponse ouverte :** Le logging consiste à enregistrer des événements discrets qui se sont produits ("l'utilisateur X s'est connecté"). Le monitoring consiste à observer l'évolution de métriques agrégées et continues dans le temps ("le CPU est à 80%", "la latence moyenne est de 200ms").