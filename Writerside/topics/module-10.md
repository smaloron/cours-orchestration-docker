# Module 10 : Bonnes Pratiques, Observabilité et Écosystème Kubernetes

Félicitations ! Vous avez parcouru un long chemin. Vous avez commencé avec un simple conteneur Docker et vous êtes
maintenant capable de déployer des applications complexes, connectées, configurables et persistantes sur Kubernetes, le
standard de l'orchestration. Vous avez assemblé votre Formule 1 pièce par pièce, vous savez la piloter, la ravitailler
et même changer ses pneus.

Mais une course ne se gagne pas seulement sur la piste. Elle se gagne aussi dans les stands, avec les ingénieurs qui
analysent les données de télémétrie, et avec la stratégie globale qui permet de s'adapter à toutes les situations. Ce
dernier module est consacré à cet aspect "méta" : comment exposer nos applications de manière intelligente, comment les
surveiller, et quels outils utiliser pour être encore plus efficaces. Nous conclurons en comparant Swarm et Kubernetes
pour vous aider à choisir le bon outil pour le bon travail.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** le rôle d'un Ingress pour une gestion avancée du trafic entrant.
* **Comprendre** les bases de l'observabilité : logging, monitoring et tracing.
* **Identifier** des outils clés de l'écosystème Kubernetes comme Helm et Kustomize.
* **Synthétiser** les forces et les faiblesses de Docker Swarm et de Kubernetes.
* **Appliquer** des bonnes pratiques générales pour le développement d'applications cloud-natives.

### Notions Abordées et Compétences du REAC

Ce module ouvre la voie vers des compétences avancées et une compréhension globale de l'écosystème.

* **Notions :** Ingress, Ingress Controller, Observabilité, Logging, Monitoring, Helm (Charts), Kustomize, Comparaison
  Swarm/Kubernetes.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Mettre en œuvre des stratégies de
      routage avancées et comprendre les enjeux de la surveillance en production.
    * **CCP4 - Participer à la gestion du cycle de vie d'une application :** Utiliser des outils de packaging pour
      standardiser et simplifier les déploiements.
    * **Veille technologique :** Acquérir une vision d'ensemble de l'écosystème Cloud Native pour continuer à se former
      et faire des choix technologiques éclairés.

---

## 10.1. Ingress : Le Grand Aiguilleur du Trafic

### Le Problème : Le chaos des `NodePort` et `LoadBalancer`

Pour exposer nos applications, nous avons utilisé des services `NodePort` ou `LoadBalancer`. C'est simple, mais ça pose
vite des problèmes :

* Avec `NodePort`, on doit gérer des ports aléatoires et peu pratiques.
* Avec `LoadBalancer`, chaque service exposé coûte de l'argent car il provisionne un équilibreur de charge dédié sur le
  cloud. Si vous avez 20 microservices à exposer, la facture grimpe vite !
* Comment gérer des noms de domaine comme `api.mondomaine.com` ou `site.mondomaine.com` ? Comment gérer le SSL/TLS ?

**Comment avoir un point d'entrée unique et intelligent pour tout notre cluster, capable de router le trafic vers le bon
service en fonction du nom d'hôte ou du chemin d'URL ?**

La solution est l'**Ingress**. L'analogie est celle du **standard téléphonique d'une grande entreprise**. Quand vous
appelez, vous ne tombez pas directement sur le bureau de la personne. Vous arrivez sur un standardiste intelligent qui
vous demande : "Qui voulez-vous joindre ?". En fonction de votre réponse, il vous redirige vers le bon service interne (
comptabilité, marketing, etc.).

### La Théorie : Le duo Ingress Controller / Ingress

Le système Ingress fonctionne avec deux composants :

1. **L'Ingress Controller :** C'est le **standardiste**. C'est une application (un ou plusieurs Pods) qui tourne dans
   votre cluster et qui écoute le trafic entrant (généralement sur les ports 80/443). Il est souvent exposé par un
   service de type `LoadBalancer`. C'est le **seul** service que vous avez besoin d'exposer de cette manière. Les plus
   populaires sont Nginx Ingress Controller, Traefik, HAProxy...
2. **L'Ingress (la ressource) :** C'est la **liste d'instructions** que vous donnez au standardiste. C'est un objet
   Kubernetes où vous définissez des règles de routage. Par exemple : "Si une requête arrive pour `api.mondomaine.com`,
   envoie-la au service `backend-svc` sur le port 8080. Si elle arrive pour `mondomaine.com/blog`, envoie-la au service
   `blog-svc`".

L'Ingress Controller surveille les ressources Ingress et reconfigure dynamiquement son routage en fonction des règles
que vous créez, modifiez ou supprimez.

```plantuml
@startuml
!theme plain
title "Architecture avec Ingress"

cloud "Internet" as Net
node "Cluster Kubernetes" {
  component "Ingress Controller\n(ex: Nginx)" as IC
  
  package "Services Internes (ClusterIP)" {
    component "Service A\n(site-web-svc)" as SvcA
    component "Service B\n(api-svc)" as SvcB
  }

  package "Ressources Ingress (Règles)" {
    component "Règle 1:\nhost: site.com\n-> service A" as RuleA
    component "Règle 2:\nhost: api.site.com\n-> service B" as RuleB
  }
}

Net --> IC : "Requête pour site.com"
Net --> IC : "Requête pour api.site.com"
IC ..> RuleA : "lit"
IC ..> RuleB : "lit"
IC --> SvcA : "Route le trafic pour site.com"
IC --> SvcB : "Route le trafic pour api.site.com"
@enduml
```

### Exercice 1 : Configurer un Ingress simple

*Cet exercice nécessite que votre cluster local ait un Ingress Controller. Minikube le fournit via un addon, Docker
Desktop et Kind nécessitent une installation manuelle.*

<procedure title="Activer l'Ingress Controller (Minikube)">

1. Si vous utilisez Minikube, activez l'addon :
   ```bash
   minikube addons enable ingress
   ```
2. Attendez quelques instants que les Pods de l'Ingress Controller démarrent.

</procedure>

**Votre mission :**

1. Déployez deux applications distinctes (par exemple, avec les images `httpd` et `traefik/whoami`). Exposez-les avec
   des services de type `ClusterIP`.
2. Créez une ressource Ingress qui définit deux règles :
    * Le trafic pour `app1.local` doit aller vers le service de la première application.
    * Le trafic pour `app2.local` doit aller vers le service de la deuxième application.
3. Testez que le routage fonctionne.

#### Correction exercice 1 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créer les déploiements et services :** `apps.yml`
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: app1-deploy
   spec:
     replicas: 1
     selector: { matchLabels: { app: app1 } }
     template:
       metadata: { labels: { app: app1 } }
       spec:
         containers:
         - name: httpd
           image: httpd:alpine
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: app1-svc
   spec:
     type: ClusterIP
     selector: { app: app1 }
     ports:
     - port: 80
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: app2-deploy
   spec:
     replicas: 1
     selector: { matchLabels: { app: app2 } }
     template:
       metadata: { labels: { app: app2 } }
       spec:
         containers:
         - name: whoami
           image: traefik/whoami
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: app2-svc
   spec:
     type: ClusterIP
     selector: { app: app2 }
     ports:
     - port: 80
   ```
   Appliquez : `kubectl apply -f apps.yml`

2. **Créer la ressource Ingress :** `ingress.yml`
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: my-apps-ingress
   spec:
     rules:
     - host: "app1.local"
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: app1-svc
               port:
                 number: 80
     - host: "app2.local"
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: app2-svc
               port:
                 number: 80
   ```
   Appliquez : `kubectl apply -f ingress.yml`

3. **Tester (avec Minikube) :**
   ```bash
   # Obtenir l'IP du cluster
   minikube ip

   # Ajouter les entrées à votre fichier /etc/hosts (nécessite les droits admin)
   # <IP_MINIKUBE> app1.local
   # <IP_MINIKUBE> app2.local

   # Ou utiliser curl avec l'option --resolve
   curl http://app1.local # Devrait retourner "It works!" de Apache
   curl http://app2.local # Devrait retourner les infos de whoami
   ```

</procedure>

---

## 10.2. Observabilité : Si vous ne pouvez pas le mesurer, vous ne pouvez pas le gérer

L'**observabilité** est la capacité de comprendre l'état interne d'un système en se basant sur ses sorties externes.
Dans Kubernetes, cela se décompose en trois piliers :

1. **Logging (Journaux) :** Que s'est-il passé ? Ce sont les événements discrets. `kubectl logs <pod_name>` est votre
   premier outil pour lire les logs d'un conteneur. Pour une gestion centralisée, des outils comme Fluentd, Loki, ou les
   services des cloud providers sont utilisés.
2. **Monitoring (Métrique) :** Comment ça va ? Ce sont des mesures numériques agrégées dans le temps (utilisation CPU,
   RAM, nombre de requêtes par seconde, latence...). L'outil standard dans l'écosystème Kubernetes est **Prometheus**
   pour la collecte et le stockage, et **Grafana** pour la visualisation sous forme de tableaux de bord.
3. **Tracing (Traçage distribué) :** Où est le problème ? Dans une architecture microservices, une seule requête
   utilisateur peut traverser 10 services différents. Si elle est lente, où est le goulot d'étranglement ? Le tracing
   permet de suivre le parcours d'une requête à travers tous les services pour identifier les points de latence. Des
   outils comme Jaeger ou Zipkin sont utilisés pour cela.

---

## 10.3. Écosystème Kubernetes : Le gestionnaire de paquets

Déployer une application simple avec `kubectl apply` et quelques fichiers YAML, c'est facile. Mais déployer une
application complexe comme GitLab, qui contient plus de 10 services, des ConfigMaps, des Secrets, etc., devient un
cauchemar à gérer.

**Comment packager une application Kubernetes et toutes ses dépendances pour la déployer, la versionner et la partager
facilement ?**

### A. Helm : Le gestionnaire de paquets pour Kubernetes

Helm est l'équivalent de `apt`, `yum`, ou `npm` pour Kubernetes. Il fonctionne avec des "paquets" appelés **Charts**.

* Un **Chart** est un ensemble de fichiers qui décrit une application Kubernetes. Il utilise des modèles (templates)
  pour les fichiers YAML.
* Vous pouvez configurer une application en surchargeant des valeurs par défaut dans un fichier `values.yml`, sans
  jamais toucher aux modèles complexes.
* Avec une seule commande (`helm install mon-gitlab gitlab/gitlab`), vous pouvez déployer une application complète et
  pré-configurée.
* Helm gère les mises à jour (`helm upgrade`) et les rollbacks.

### B. Kustomize : La personnalisation des manifestes

Kustomize est une alternative intégrée à `kubectl`. Il permet de prendre un ensemble de manifestes YAML de base et d'y
appliquer des "patchs" ou des "superpositions" (overlays) pour différents environnements, sans utiliser de templates.
Par exemple, vous pouvez avoir une base commune, et un `kustomization.yml` pour l'environnement de production qui change
le nombre de répliques et l'URL de la base de données.

---

## 10.4. Synthèse et Comparaison : Swarm vs. Kubernetes

Maintenant que vous connaissez les deux, quel outil choisir ?

| Critère             | Docker Swarm                                   | Kubernetes (K8s)                                   |
|:--------------------|:-----------------------------------------------|:---------------------------------------------------|
| **Simplicité**      | ★★★★★ (Très simple, intégré à Docker)          | ★★☆☆☆ (Courbe d'apprentissage élevée)              |
| **Installation**    | ★★★★★ (Une seule commande `docker swarm init`) | ★★☆☆☆ (Complexe, nécessite des outils dédiés)      |
| **Scalabilité**     | Bonne (des milliers de nœuds)                  | Excellente (des dizaines de milliers de nœuds)     |
| **Fonctionnalités** | Fonctions de base (déploiement, scaling...)    | Très riche (politiques réseau, stockage avancé...) |
| **Extensibilité**   | Limitée                                        | Très élevée (CRD, opérateurs...)                   |
| **Écosystème**      | Petit (centré sur Docker)                      | Immense (CNCF, des centaines d'outils)             |
| **Adoption**        | Niche, PME, environnements simples             | Standard de l'industrie, tous les clouds           |

**L'analogie finale :**

* **Docker Swarm** est une **excellente voiture de tourisme**. Elle vous emmènera partout de manière fiable et
  confortable, avec une prise en main immédiate. Parfait pour des trajets simples et des équipes qui veulent aller vite
  sans se poser de questions.
* **Kubernetes** est un **cockpit d'avion de ligne**. La courbe d'apprentissage est immense, il faut une checklist avant
  chaque décollage, mais il peut traverser les océans, s'adapter à toutes les météos et est soutenu par toute l'
  industrie aéronautique mondiale.

**Quand utiliser lequel ?**

* **Utilisez Swarm si :** vous êtes une petite équipe, vous êtes déjà expert de l'écosystème Docker, vos besoins sont
  simples et vous privilégiez la vitesse de mise en œuvre.
* **Utilisez Kubernetes si :** vous visez une portabilité maximale entre les clouds, vous avez besoin de fonctionnalités
  avancées, vous construisez une plateforme pour de nombreuses équipes, ou si vous voulez simplement utiliser le
  standard de l'industrie.

---

### Auto-évaluation

Testez vos connaissances ! Voici les réponses à toutes les auto-évaluations des modules.

<details>
<summary>Correction de toutes les auto-évaluations</summary>

**Module 1 :** 1.c, 2.b, 3.b, 4.(Orchestre=App, Chef=Compose, Partition=YAML), 5.(Worker a besoin de parler à la BDD et
à Redis, qui sont sur des réseaux différents pour l'isolation)
**Module 2 :** 1.b, 2.b, 3.b, 4.(Ex: équipe de maintenance qui surveille des robots. Si un robot tombe, l'équipe en
envoie un autre), 5.(Éviter que le manager soit un SPOF. Si le leader tombe, un autre prend le relais)
**Module 3 :** 1.b, 2.c, 3.b, 4.(Permet de déployer sans interruption de service pour l'utilisateur), 5.(Max 7: 3
anciens tournent, K8s crée 2 nouveaux (maxSurge), puis arrête 2 anciens. On a 3+2=5. Erreur de raisonnement courant. La
bonne réponse dépend de `maxUnavailable` et `maxSurge`. Si `maxUnavailable=1` et `maxSurge=1`, on arrête 1 (total 4), on
crée 1 (total 5), on arrête 1 (total 4)... max est `replicas - maxUnavailable + maxSurge`. Ici, `5 - 1 + 1 = 5`. Avec
`parallelism=2` dans Swarm, c'est plus simple : 2 sont arrêtés, 2 sont démarrés, etc.)
**Module 4 :** 1.b, 2.c, 3.b, 4.(Secret=données sensibles, accès contrôlé, pas en clair. Config=données non sensibles,
publiques), 5.(Vérifier les logs du conteneur en boucle, `kubectl describe pod` pour voir les événements et les raisons
du redémarrage, vérifier que le healthcheck est correct et que l'app répond bien)
**Module 5 :** 1.d, 2.b, 3.c, 4.(Scheduler choisit le nœud, Kubelet exécute sur le nœud), 5.(Point de contrôle unique,
validation, authentification, audit)
**Module 6 :** 1.b, 2.b, 3.c, 4.(C'est le modèle, la "recette" du Pod à créer), 5.(Le ReplicaSet qui gère le Pod va
détecter qu'il manque une réplique et en créera immédiatement une nouvelle pour atteindre l'état désiré de 3)
**Module 7 :** 1.b, 2.d, 3.c, 4.(`port` est le port exposé par le Service, `targetPort` est le port du conteneur vers
lequel le trafic est envoyé), 5.(Il lie l'accès à l'IP d'un nœud spécifique, ce qui est fragile, et expose un port haut,
peu pratique pour les utilisateurs)
**Module 8 :** 1.b, 2.c, 3.b, 4.(Les variables d'environnement sont plus faciles à inspecter et peuvent fuiter dans les
logs. Les fichiers ont des permissions plus granulaires), 5.(Par défaut, rien. Il faut déclencher un redéploiement pour
que les Pods rechargent la configuration)
**Module 9 :** 1.b, 2.b, 3.c, 4.(Un PVC demande du stockage en spécifiant une SC. La SC sait comment provisionner un PV
qui correspondra au PVC), 5.(Pour les initialisations, les mises à jour, la gestion des quorums... Le nœud 1 doit être
entièrement prêt avant que le nœud 2 ne le rejoigne)
**Module 10 (auto-évaluation d'aujourd'hui) :** 1.c, 2.b, 3.b, 4.(Helm est un gestionnaire de paquets avec templating,
Kustomize est un outil de personnalisation par patching), 5.(Le logging regarde des événements passés, le monitoring
suit des métriques continues dans le temps)

</details>

---

### Conclusion Générale

Quel voyage ! Vous avez commencé avec les fondations de Docker et vous terminez avec une compréhension solide de
l'orchestration de conteneurs, de la simplicité de Swarm à la puissance de Kubernetes. Vous avez appris à déployer,
connecter, configurer, sécuriser et persister des applications dans des environnements distribués.

Vous n'êtes pas seulement un développeur, vous êtes maintenant un **Concepteur Développeur d'Application** conscient des
enjeux de la production et du cycle de vie de vos créations. Le monde du Cloud Native est vaste et en constante
évolution, mais vous possédez désormais la carte et la boussole pour le naviguer avec confiance.

Votre prochaine étape ? La pratique ! Prenez les projets suggérés, inventez les vôtres, explorez les outils de
l'écosystème. L'apprentissage ne fait que commencer.

### Suggestions de Projets pour Pratiquer

* **Débutant : Déployer une application avec Helm**
    * **Description :** Installez Helm et déployez une application simple depuis un dépôt de charts public, comme le
      Bitnami ou Artifact Hub.
    * **Piste Technique :** Installez le client Helm. Ajoutez un dépôt (
      `helm repo add bitnami https://charts.bitnami.com/bitnami`). Cherchez un chart simple comme `bitnami/nginx` (
      `helm search repo nginx`). Déployez-le avec `helm install my-nginx bitnami/nginx`. Explorez les options de
      configuration avec `helm show values bitnami/nginx`.

* **Intermédiaire : Créer votre propre Chart Helm**
    * **Description :** Prenez l'application front-end/back-end que nous avons déployée avec `kubectl` et transformez-la
      en un Chart Helm.
    * **Piste Technique :** Utilisez `helm create my-app` pour générer un squelette de chart. Déplacez vos manifestes de
      Deployment et de Service dans le répertoire `templates/`. Remplacez les valeurs en dur (comme le nombre de
      répliques ou la version de l'image) par des variables de template (ex: `{{ .Values.replicaCount }}`). Déployez
      votre application avec `helm install`.

* **Avancé : Mettre en place une stack de monitoring de base**
    * **Description :** Déployez Prometheus et Grafana dans votre cluster pour commencer à collecter et visualiser des
      métriques sur vos nœuds et vos Pods.
    * **Piste Technique :** Le moyen le plus simple est d'utiliser le Chart Helm `kube-prometheus-stack`. Il déploie
      Prometheus, Grafana, et un ensemble d'exportateurs et de tableaux de bord pré-configurés. Déployez-le, puis
      accédez à l'interface de Grafana (via un `port-forward` ou un Ingress) et explorez les tableaux de bord qui ont
      été créés automatiquement. C'est un pas de géant vers l'opérabilité de niveau production.