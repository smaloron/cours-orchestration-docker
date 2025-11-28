# Module 5 : Introduction à Kubernetes et à son Architecture

Jusqu'à présent, nous avons utilisé Docker Swarm, un outil formidable que l'on pourrait comparer à une voiture de sport
de série : elle est élégante, incroyablement performante, facile à prendre en main et parfaite pour 90% des trajets.
Vous savez maintenant la piloter avec brio.

Mais que se passe-t-il si vous devez participer à une course de Formule 1 ? Vous avez besoin de plus de contrôle, de
plus de réglages fins, d'une équipe de mécaniciens spécialisés et d'un écosystème d'outils de pointe. Vous avez besoin
d'une machine conçue pour la performance et la flexibilité extrêmes. Cette Formule 1 de l'orchestration, c'est *
*Kubernetes** (souvent abrégé en **K8s**).

Ce module est votre premier tour de piste. Nous n'allons pas encore pousser le moteur à fond, mais plutôt nous
familiariser avec le cockpit, comprendre le rôle de chaque bouton et écouter le son du moteur. C'est une étape
fondamentale pour devenir un pilote d'élite.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** les raisons de la popularité de Kubernetes et ses différences avec Docker Swarm.
* **Décrire** l'architecture de Kubernetes, en distinguant le Control Plane des Worker Nodes.
* **Identifier** le rôle de chaque composant principal (API Server, etcd, Scheduler, Kubelet...).
* **Installer** un environnement Kubernetes local pour le développement.
* **Interagir** avec un cluster Kubernetes en utilisant la commande de base `kubectl`.

### Notions Abordées et Compétences du REAC

Ce module pose les bases théoriques indispensables pour travailler avec les technologies cloud-native.

* **Notions :** Kubernetes (K8s), CNCF, Control Plane, Worker Node, API Server, etcd, Scheduler, Controller Manager,
  Kubelet, Kube-proxy, `kubectl`, Minikube, Kind.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Comprendre l'architecture standard de l'
      industrie pour le déploiement d'applications distribuées et les services qu'elle offre.
    * **Veille technologique :** Se familiariser avec l'outil leader du marché de l'orchestration pour rester pertinent
      et adaptable aux exigences des entreprises modernes.

---

## 5.1. Pourquoi Kubernetes ? La puissance de l'écosystème

### Le Problème : Au-delà de l'orchestration de base

Docker Swarm fait très bien son travail : il déploie, scale et maintient des conteneurs en vie. Mais les besoins des
applications modernes sont de plus en plus complexes.

* Comment gérer des règles réseau très fines pour dire "seul le service A peut parler au service B sur le port 3306" ?
* Comment provisionner automatiquement du stockage sur un cloud public (AWS, Google Cloud, Azure) quand mon application
  en a besoin ?
* Comment packager mon application et toutes ses configurations Kubernetes pour la partager et la déployer en une seule
  commande ?

**Swarm est dogmatique (opinionated) et intégré**, ce qui le rend simple. **Kubernetes est modulaire et extensible**, ce
qui le rend infiniment puissant.

L'analogie est celle d'un **smartphone**. Docker Swarm, c'est comme un iPhone : il est parfaitement intégré, simple
d'utilisation, et tout fonctionne "out of the box". Kubernetes, c'est comme Android : il est ouvert, massivement
personnalisable, et bénéficie d'un écosystème gigantesque de "constructeurs" (les fournisseurs de cloud) et d'applications (les outils de la CNCF) qui viennent se greffer dessus.

### La Théorie : Un standard gouverné par la communauté

Kubernetes n'est pas le projet d'une seule entreprise. Il a été créé par Google (basé sur leur expérience interne avec
un système nommé Borg) puis donné à une fondation neutre, la **CNCF (Cloud Native Computing Foundation)**. Ce détail est
crucial, car il a permis à toute l'industrie (Microsoft, Amazon, Google, IBM, etc.) d'adopter Kubernetes comme un *
*standard de fait**.

Les avantages qui en découlent sont immenses :

* **Portabilité :** Une application conçue pour Kubernetes tournera de la même manière sur votre laptop, sur un serveur
  dans votre entreprise (on-premise), ou sur n'importe quel cloud public.
* **Extensibilité :** Kubernetes est conçu comme un ensemble de briques. On peut facilement en ajouter de nouvelles pour
  lui apprendre à gérer de nouveaux types de ressources (bases de données, GPU...).
* **Écosystème gigantesque :** Des centaines d'outils gravitent autour de Kubernetes pour le monitoring (Prometheus), le
  service mesh (Istio), le packaging (Helm), etc.
* **Communauté massive :** Si vous avez un problème, il est presque certain que quelqu'un l'a déjà eu et que la solution
  est documentée.

---

## 5.2. Architecture de Kubernetes : La Tête et les Bras

### Le Problème : Comment une machine aussi complexe peut-elle fonctionner ?

Un cluster Kubernetes peut être composé de centaines de machines. Comment un système aussi distribué peut-il prendre des
décisions cohérentes, savoir ce qui se passe partout en temps réel et s'auto-réparer ?

La clé est une séparation claire des rôles, très similaire à celle de Swarm (Managers vs Workers), mais avec des
composants plus spécialisés. Kubernetes sépare son architecture en deux parties :

1. Le **Control Plane** (le cerveau, le centre de commandement) : C'est là que toutes les décisions sont prises.
2. Les **Worker Nodes** (les bras, les ouvriers) : C'est là que le travail (faire tourner des conteneurs) est exécuté.

Reprenons notre analogie du **restaurant sophistiqué**.

### La Théorie : Les composants du Control Plane et des Workers

#### A. Le Control Plane (Le bureau du manager)

C'est le centre névralgique. Il ne cuisine aucun plat (ne fait tourner aucun conteneur applicatif) mais s'assure que le
restaurant fonctionne.

* **API Server :** Le **maître d'hôtel**. C'est la seule et unique porte d'entrée du cluster. Toutes les
  communications (de vous, des autres composants) passent par lui. Il valide les requêtes, les authentifie et met à jour
  l'état du cluster.
* **etcd :** Le **livre de comptes et de commandes ultra-fiable**. C'est la base de données du cluster. Elle stocke
  l'état désiré de TOUT : "je veux 3 serveurs web", "tel service doit être accessible sur tel port", etc. C'est la
  source de vérité absolue. Si `etcd` est perdu, votre cluster est perdu.
* **Scheduler :** Le **planificateur de tables**. Quand une nouvelle commande arrive ("déployer un conteneur"), le
  Scheduler regarde les tables disponibles (les Worker Nodes), vérifie celles qui ont assez de place (CPU, RAM) et y
  assigne la commande. Il ne fait que choisir, il ne place pas le client lui-même.
* **Controller Manager :** Le **manager qui fait les rondes**. C'est un ensemble de "contrôleurs" qui exécutent des
  boucles de réconciliation. Le contrôleur de réplication, par exemple, regarde en permanence `etcd` ("état désiré : 3
  serveurs web") et l'état réel ("état actuel : 2 serveurs web qui tournent"). S'il y a une différence, il demande à
  l'API Server de corriger la situation ("créer un serveur web").

#### B. Le Worker Node (La cuisine)

C'est là que les applications tournent. Chaque Worker Node est une machine (physique ou virtuelle).

* **Kubelet :** Le **chef de partie de la station de cuisine**. C'est l'agent Kubernetes principal qui tourne sur chaque
  Worker. Il communique avec l'API Server pour savoir quels conteneurs il est censé faire tourner sur sa station, et il
  s'assure qu'ils sont en bonne santé. C'est lui qui "donne les ordres" au Container Runtime.
* **Kube-proxy :** Le **gestionnaire du réseau local**. C'est un proxy qui tourne sur chaque Worker. Il gère les règles
  réseau de la machine pour s'assurer que le trafic arrivant sur le Worker est correctement routé vers le bon conteneur.
* **Container Runtime :** L'**outil de cuisine** (le four, la plaque de cuisson). C'est le logiciel qui fait tourner les
  conteneurs. Le plus souvent, c'est `containerd` ou `cri-o`. Docker peut aussi être utilisé.

```plantuml
@startuml
!theme plain

cloud "Utilisateurs" as User {
  actor "Dev"
}

node "Control Plane (Master Node)" {
  component "API Server" as API
  component "etcd" as ETCD
  component "Scheduler" as Sched
  component "Controller Manager" as CM

  API <--> ETCD
  API <--> Sched
  API <--> CM
}

node "Worker Node 1" as W1 {
  component "Kubelet" as K1
  component "Kube-proxy" as KP1
  database "Container\nRuntime" as CR1
  K1 <--> CR1
}

node "Worker Node 2" as W2 {
  component "Kubelet" as K2
  component "Kube-proxy" as KP2
  database "Container\nRuntime" as CR2
  K2 <--> CR2
}

Dev --> API : "kubectl"

API --down--> K1 : "Ordres"
K1 --up--> API : "État"

API --down--> K2 : "Ordres"
K2 --up--> API : "État"

@enduml
```

---

## 5.3. Interaction avec Kubernetes : `kubectl`

### Le Problème : Comment parler au Maître d'Hôtel ?

Nous avons ce cerveau puissant, l'API Server. Comment lui envoyer nos ordres de manière standardisée et efficace ?

La réponse est `kubectl` (prononcez "kube control" ou "kube cuttle"). C'est l'outil en ligne de commande, le couteau
suisse indispensable pour tout utilisateur de Kubernetes. C'est votre téléphone pour appeler le maître d'hôtel (l'API
Server) et passer vos commandes.

La syntaxe de base est très structurée et facile à retenir :
`kubectl <verbe> <ressource> [nom_de_la_ressource] [options]`

* **Verbes :** `get`, `describe`, `create`, `apply`, `delete`, `logs`...
* **Ressources :** `nodes`, `pods`, `services`, `deployments`...

Vous n'apprendrez pas tout aujourd'hui, mais nous allons commencer par la commande la plus fondamentale : vérifier que
notre cluster est bien vivant.

---

## 5.4. Mise en Place d'un Environnement Local Kubernetes

### Le Problème : Je n'ai pas 3 serveurs sous mon bureau !

Comment pratiquer et tester Kubernetes sans avoir accès à un fournisseur de cloud ou à plusieurs machines physiques ?
Heureusement, il existe de nombreux outils excellents pour faire tourner un cluster Kubernetes complet directement sur
votre machine de développement.

* **Docker Desktop :** La solution la plus simple si vous l'avez déjà. Il suffit de cocher une case dans les préférences
  pour activer un cluster Kubernetes mono-nœud.
* **Minikube :** L'outil historique. Il crée une machine virtuelle (ou un conteneur Docker) sur votre machine et y
  installe un cluster complet. Très robuste.
* **Kind (Kubernetes IN Docker) :** Une approche plus moderne et très légère. Il utilise des conteneurs Docker comme "
  nœuds" de votre cluster. Permet de créer des clusters multi-nœuds très facilement.
* **K3s/K3d :** Une distribution Kubernetes très allégée, parfaite pour le développement et l'IoT. K3d permet de la
  lancer dans Docker.

<warning>
Pour commencer, nous recommandons **Docker Desktop** pour sa simplicité ou **Kind** pour sa légèreté et sa flexibilité.
</warning>

## Exercice Pratique / TP : Installer un cluster local et le vérifier

Votre mission est de mettre en place un cluster Kubernetes fonctionnel sur votre machine et de prouver qu'il fonctionne.

<tabs>
<tab title="Avec Docker Desktop">

1. Ouvrez les **Preferences** (ou **Settings**) de Docker Desktop.
2. Allez dans la section **Kubernetes**.
3. Cochez la case **Enable Kubernetes**.
4. Cliquez sur **Apply & Restart**. L'installation peut prendre plusieurs minutes la première fois.
5. Une fois que l'icône Kubernetes en bas à gauche est verte, ouvrez un terminal.
6. Docker Desktop a automatiquement configuré `kubectl` pour vous. Exécutez la commande :
   ```bash
   kubectl get nodes
   ```

</tab>
<tab title="Avec Kind">

1. **Installez Kind.** Suivez les instructions sur le site
   officiel : [https://kind.sigs.k8s.io/docs/user/quick-start/#installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
   *(Sur macOS avec Homebrew: `brew install kind`)*
2. **Installez `kubectl`** si ce n'est pas déjà fait. Suivez les instructions
   ici : [https://kubernetes.io/docs/tasks/tools/install-kubectl/](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
   *(Sur macOS avec Homebrew: `brew install kubectl`)*
3. **Créez un cluster :**
   ```bash
   kind create cluster
   ```
   Kind va télécharger les images nécessaires et démarrer un cluster mono-nœud dans un conteneur Docker.
4. **Vérifiez le cluster :**
   ```bash
   kubectl get nodes
   ```

</tab>
</tabs>

#### Correction exercice / TP {collapsible="true"}

Quelle que soit la méthode choisie, le résultat de la commande `kubectl get nodes` devrait ressembler à ceci :

```
NAME                 STATUS   ROLES           AGE   VERSION
docker-desktop       Ready    control-plane   25d   v1.25.4
# ou pour Kind :
# kind-control-plane   Ready    control-plane   5m    v1.27.1
```

* **NAME :** Le nom de votre nœud.
* **STATUS :** `Ready` signifie que le nœud est sain et prêt à accepter du travail.
* **ROLES :** Indique que ce nœud fait office de Control Plane (et aussi de Worker dans une configuration locale).
* **AGE :** Depuis combien de temps le nœud est en marche.
* **VERSION :** La version de Kubernetes.

Si vous obtenez cette sortie, félicitations ! Vous avez un cluster Kubernetes fonctionnel à votre disposition.

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quel composant du Control Plane est la "source de vérité" qui stocke l'état du cluster ?**
   a) API Server
   b) Scheduler
   c) Kubelet
   d) etcd

2. **Vous voulez savoir combien de nœuds sont dans votre cluster et leur état. Quelle commande `kubectl`
   utiliseriez-vous ?**
   a) `kubectl list nodes`
   b) `kubectl get nodes`
   c) `kubectl describe cluster`
   d) `kubectl cluster-info`

3. **Quel composant tourne sur *chaque* Worker Node pour communiquer avec l'API Server et gérer les conteneurs sur ce
   nœud ?**
   a) Le Scheduler
   b) etcd
   c) Le Kubelet
   d) Le Controller Manager

**Questions Ouvertes :**

4. Expliquez avec vos propres mots la différence de rôle entre le Scheduler et le Kubelet.
5. Pourquoi est-il crucial que toutes les communications passent par l'API Server au lieu que les composants
   communiquent directement entre eux ?

---

## Conclusion

Vous avez franchi le seuil et êtes entré dans le monde de Kubernetes. Vous comprenez maintenant **pourquoi** cet outil
est devenu un standard, et vous avez une vision claire de son **architecture** interne. Vous savez faire la différence
entre le cerveau (Control Plane) et les bras (Worker Nodes) et vous avez identifié les acteurs clés de chaque partie.

Plus important encore, vous avez votre propre cluster de développement qui tourne sur votre machine et vous avez échangé
vos premiers mots avec lui via `kubectl`. Votre "Formule 1" est sur la ligne de départ, moteur allumé. Dans le prochain
module, nous passerons la première vitesse : nous apprendrons à déployer notre première application en utilisant les
briques de base de Kubernetes : les **Pods** et les **Deployments**.

### Suggestions de Projets pour Pratiquer

* **Débutant : Explorer `kubectl`**
    * **Description :** Familiarisez-vous avec les commandes `kubectl` de base pour inspecter votre cluster.
    * **Piste Technique :** Essayez les commandes `kubectl cluster-info`, `kubectl get all`, `kubectl version`,
      `kubectl describe node <nom_de_votre_noeud>`. Lisez la sortie et essayez de comprendre ce que chaque commande vous
      apprend sur votre cluster.

* **Intermédiaire : Installer le Kubernetes Dashboard**
    * **Description :** Déployez le Dashboard Kubernetes, une interface web officielle pour visualiser et gérer votre
      cluster.
    * **Piste Technique :** Suivez le tutoriel
      officiel ([https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)).
      Cela vous forcera à utiliser `kubectl apply` pour déployer des configurations depuis un fichier YAML et
      `kubectl proxy` pour accéder à l'interface. C'est un excellent premier contact avec les déploiements réels.

* **Avancé : Créer un cluster Kind multi-nœuds**
    * **Description :** Détruisez votre cluster Kind mono-nœud (`kind delete cluster`) et créez-en un nouveau avec un
      nœud Control Plane et deux Worker Nodes.
    * **Piste Technique :** Créez un fichier de configuration YAML pour Kind (ex: `kind-config.yaml`) qui décrit la
      topologie du cluster souhaitée. Utilisez ensuite la commande `kind create cluster --config kind-config.yaml`.
      Vérifiez le résultat avec `kubectl get nodes`. Cela vous donne une meilleure simulation d'un environnement de
      production.