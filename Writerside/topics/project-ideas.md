# Projets de Fin de Formation et Pistes pour Aller Plus Loin

Félicitations ! Vous êtes arrivé au terme de ce parcours intensif, des fondations de Docker à l'orchestration avancée
avec Kubernetes. Vous avez assemblé un savoir-faire technique considérable, mais comme pour tout artisan, c'est en
forgeant que l'on devient forgeron. La connaissance est une carte, mais la compétence s'acquiert en parcourant le
terrain.

Cette section est votre guide pour l'aventure qui commence maintenant. Elle vous propose une série de projets, de
difficulté croissante, conçus pour vous faire pratiquer, combiner et maîtriser les concepts que nous avons abordés.
Chaque projet est une mission qui vous demandera de mobiliser vos nouvelles compétences pour construire des solutions
concrètes et réalistes. Lancez-vous, expérimentez, faites des erreurs et apprenez-en. C'est ainsi que vous deviendrez un
véritable Concepteur Développeur d'Application, à l'aise avec les technologies Cloud Native.

## Suggestions de Projets Complets

### Projets de Niveau Débutant

Ces projets visent à renforcer les bases de la conteneurisation et de l'orchestration simple.

* **Projet 1 : Dockeriser une application Legacy**
    * **(Niveau : Débutant)**
    * **Objectif :** Prendre une application existante (PHP/MySQL, Python/Flask, Node/Express...) qui tourne
      traditionnellement sur une machine virtuelle ou un serveur bare-metal, et la conteneuriser entièrement.
    * **Piste Technique :**
        1. Écrivez un **`Dockerfile`** pour le code de l'application (le front-end/back-end). Assurez-vous d'optimiser
           la taille de l'image et d'utiliser les bonnes pratiques (multi-stage builds si applicable).
        2. Créez un fichier **`docker-compose.yml`** pour lancer l'application et sa base de données (en utilisant une
           image officielle comme `mysql` ou `postgres`).
        3. Configurez les **réseaux** pour la communication et utilisez des **volumes** nommés pour garantir la
           persistance des données de la base.
        4. Documentez la procédure pour qu'un autre développeur puisse lancer toute l'application avec une seule
           commande (`docker-compose up`).

* **Projet 2 : Site Statique Haute Disponibilité sur Swarm**
    * **(Niveau : Débutant)**
    * **Objectif :** Déployer un site web statique simple sur un cluster Docker Swarm et s'assurer qu'il reste
      accessible même en cas de panne d'un nœud.
    * **Piste Technique :**
        1. Créez un `index.html` simple.
        2. Écrivez un `Dockerfile` qui copie ce fichier dans une image `nginx:alpine`. Poussez cette image sur Docker
           Hub.
        3. Initialisez un cluster Swarm (même en local avec des VMs).
        4. Déployez votre image en tant que **service** avec `docker service create`, en demandant **3 répliques**.
        5. Testez l'accès via le **Routing Mesh** sur le port publié.
        6. Simulez une panne en "drainant" un des nœuds workers (
           `docker node update --availability drain <nom_du_noeud>`). Observez comment Swarm déplace automatiquement le
           Pod vers un autre nœud et vérifiez que votre site est toujours accessible sans interruption.

### Projets de Niveau Intermédiaire

Ces projets vous demanderont de combiner plusieurs concepts et de construire des architectures plus complexes.

* **Projet 3 : Déploiement d'un CMS complet sur Kubernetes**
    * **(Niveau : Intermédiaire)**
    * **Objectif :** Déployer un système de gestion de contenu comme WordPress ou Ghost sur Kubernetes, en respectant
      les bonnes pratiques de gestion de la configuration et des données.
    * **Piste Technique :**
        1. **Base de données :** Déployez MySQL ou MariaDB en utilisant un **`StatefulSet`** pour garantir une identité
           stable. Le stockage des données doit être géré par un **`PersistentVolumeClaim`**.
        2. **Secrets :** Créez un **`Secret`** Kubernetes pour stocker le mot de passe root et le mot de passe de
           l'utilisateur de la base de données. Ne les mettez jamais en clair dans les manifestes.
        3. **Application :** Déployez le CMS (ex: `wordpress`) avec un **`Deployment`**. Injectez les identifiants de la
           base de données depuis le `Secret` en tant que **variables d'environnement**.
        4. **Stockage des uploads :** Le CMS aura besoin d'un stockage persistant pour les fichiers uploadés (images,
           thèmes...). Créez un autre **`PersistentVolumeClaim`** pour cela et montez-le dans le Pod du CMS.
        5. **Exposition :** Exposez le tout via un service **`NodePort`** ou, encore mieux, un **`Ingress`**.

* **Projet 4 : Création d'un Chart Helm pour une application microservices**
    * **(Niveau : Intermédiaire)**
    * **Objectif :** "Packager" une application multi-composants (comme l'application de vote) dans un Chart Helm
      réutilisable et configurable.
    * **Piste Technique :**
        1. Utilisez `helm create vote-app` pour générer la structure du Chart.
        2. Transformez vos manifestes YAML statiques (Deployments, Services...) en **templates** dans le répertoire
           `templates/`.
        3. Identifiez les valeurs qui doivent être configurables (nombre de répliques, version de l'image, ports...) et
           remplacez-les par des variables Helm (ex:
           `image: {{ .Values.vote.image.repository }}:{{ .Values.vote.image.tag }}`).
        4. Structurez votre fichier **`values.yml`** pour qu'il soit clair et facile à utiliser.
        5. Ajoutez une section `notes.txt` pour afficher des instructions utiles à l'utilisateur après l'installation.
        6. Entraînez-vous à déployer votre application avec `helm install` et à la mettre à jour avec `helm upgrade` en
           modifiant les valeurs.

### Projets de Niveau Avancé

Ces projets vous plongent dans des scénarios de production et des outils de l'écosystème avancé.

* **Projet 5 : Mise en place d'une CI/CD simple avec GitLab/Jenkins sur Kubernetes**
    * **(Niveau : Avancé)**
    * **Objectif :** Créer un pipeline d'intégration et de déploiement continus qui prend le code d'une application,
      construit une image Docker, la pousse dans un registre, et la déploie automatiquement sur votre cluster
      Kubernetes.
    * **Piste Technique :**
        1. **Déployez un outil de CI/CD** (comme Jenkins ou un GitLab Runner) à l'intérieur de votre cluster Kubernetes.
           Utilisez leur Chart Helm officiel pour cela.
        2. **Configurez le pipeline :** Créez un `Jenkinsfile` ou un `.gitlab-ci.yml`. Le pipeline devra :
            * Étape `build` : Utiliser un outil comme Kaniko ou Docker-in-Docker pour construire l'image Docker de votre
              application à l'intérieur du cluster, sans exposer le socket Docker de l'hôte.
            * Étape `push` : Tagger l'image et la pousser vers un registre (Docker Hub, GitLab Registry, Harbor...). Les
              credentials du registre doivent être stockés dans des **`Secrets`** Kubernetes et utilisés par le
              pipeline.
            * Étape `deploy` : Utiliser `kubectl` (ou Kustomize/Helm) dans le pipeline pour appliquer les nouveaux
              manifestes ou mettre à jour un Deployment existant avec le tag de la nouvelle image.
        3. Testez le tout en faisant un `git push` sur votre repository d'application.

* **Projet 6 : Mettre en place le monitoring et l'alerting de base**
    * **(Niveau : Avancé)**
    * **Objectif :** Déployer une stack de monitoring complète avec Prometheus et Grafana pour superviser votre cluster
      Kubernetes et une application, et configurer une alerte simple.
    * **Piste Technique :**
        1. Déployez la stack **`kube-prometheus-stack`** via son Chart Helm. C'est le moyen le plus rapide et complet.
        2. **Explorez les tableaux de bord Grafana** pré-configurés pour avoir une vision de la santé de votre cluster (
           CPU/RAM des nœuds, état des Pods...).
        3. **Instrumentez votre application :** Ajoutez une librairie client Prometheus à votre code (la plupart des
           langages en ont une) pour exposer des métriques métiers (ex: `http_requests_total`, `active_users`).
        4. Configurez Prometheus pour qu'il "scrape" (collecte) les métriques de votre application en créant une
           ressource `ServiceMonitor`.
        5. **Créez un tableau de bord personnalisé** dans Grafana pour visualiser vos métriques applicatives.
        6. **Configurez une règle d'alerte** dans Prometheus (via une ressource `PrometheusRule`) qui se déclenche si,
           par exemple, le taux d'erreurs 500 de votre application dépasse un certain seuil.

## Pour Aller Plus Loin

L'univers Cloud Native est en perpétuelle expansion. Voici quelques pistes pour continuer votre exploration :

* **Documentation Officielle :** Vos meilleures amies seront toujours les documentations
  de [Docker](https://docs.docker.com/) et [Kubernetes](https://kubernetes.io/docs/). Elles sont exhaustives, à jour et
  contiennent de nombreux tutoriels.
* **Service Mesh :** Explorez des outils comme **Istio** ou **Linkerd**. Ils ajoutent une couche de réseau intelligente
  au-dessus de Kubernetes pour gérer la sécurité (mTLS), le routing avancé, l'observabilité et la résilience de manière
  transparente pour les applications.
* **GitOps :** Découvrez des outils comme **ArgoCD** ou **Flux**. Ils implémentent le principe de GitOps, où un
  repository Git devient la seule source de vérité pour l'état de votre cluster. Les déploiements se font par
  `git push`.
* **Politiques de Sécurité :** Intéressez-vous à **OPA (Open Policy Agent)** ou **Kyverno** pour définir des politiques
  de sécurité granulaires dans votre cluster (ex: "interdire les images qui ne viennent pas de notre registre privé", "
  exiger que tous les Pods aient des limites de ressources").
* **La communauté CNCF :** Suivez la **Cloud Native Computing Foundation** ([CNCF](https://www.cncf.io/)) et explorez
  son [Landscape](https://landscape.cncf.io/). C'est une carte de l'écosystème qui peut sembler intimidante, mais qui
  est une mine d'or pour découvrir de nouveaux outils.