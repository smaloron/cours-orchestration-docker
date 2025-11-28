# Module 7 : Exposition des Applications avec Kubernetes : Services

Nous avons fait un travail incroyable jusqu'à présent. Nos applications tournent sagement dans leurs Pods, gérées par
des Deployments qui veillent sur elles comme un berger sur son troupeau. Mais il y a un problème majeur : comment parler
à ces Pods ?

Chaque Pod a sa propre adresse IP, mais cette adresse est éphémère. Dès qu'un Pod est recréé (après un plantage, une
mise à jour, ou un redimensionnement), il obtient une nouvelle adresse IP. Tenter de communiquer directement avec les
Pods, c'est comme essayer d'appeler un ami dont le numéro de téléphone change toutes les cinq minutes. C'est impossible.

Ce module est dédié à la résolution de ce problème fondamental. Nous allons découvrir l'objet **Service**, un des
piliers de Kubernetes. Le Service est l'annuaire téléphonique stable et fiable de votre cluster. Il va nous permettre de
connecter nos applications entre elles et de les exposer au monde extérieur.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** le problème de la découverte de service et de la volatilité des adresses IP des Pods.
* **Définir** le rôle d'un Service Kubernetes en tant qu'abstraction réseau stable.
* **Distinguer** et **implémenter** les principaux types de Services (`ClusterIP`, `NodePort`, `LoadBalancer`).
* **Utiliser** les `Labels` et les `Selectors` pour lier un Service à un groupe de Pods.
* **Concevoir** une architecture de communication simple entre un front-end et un back-end dans Kubernetes.

### Notions Abordées et Compétences du REAC

Ce module est crucial pour la conception d'architectures microservices fonctionnelles.

* **Notions :** Découverte de Service (Service Discovery), IP de Pod, IP de Service (Cluster IP), Labels, Selectors,
  Service, `ClusterIP`, `NodePort`, `LoadBalancer`.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Mettre en œuvre les mécanismes de
      communication réseau entre les différents services d'une application déployée sur Kubernetes.
    * **CCP1 - Concevoir et développer les composants d'interface utilisateur :** Exposer une application front-end pour
      la rendre accessible aux utilisateurs finaux depuis l'extérieur du cluster.

---

## 7.1. Le Problème de la Découverte de Services

### L'Histoire : Le marché animé

Imaginez un grand marché en plein air. Vous avez de nombreux stands (vos Pods) qui vendent différents produits. Un
stand de "légumes" (votre back-end) et un stand de "paniers" (votre front-end). Le vendeur de paniers doit régulièrement
aller chercher des légumes frais pour remplir ses paniers.

Le problème ? Chaque matin, les stands ne se placent jamais au même endroit. L'emplacement du stand de légumes change
constamment. Le vendeur de paniers passerait toute sa journée à chercher son fournisseur, au lieu de vendre ses paniers.

**Comment donner une adresse fixe et permanente au "stand de légumes", même si le stand lui-même se déplace tous les
jours ?**

Il nous faut un **point d'information central** (un Service Kubernetes). Le vendeur de paniers n'a plus besoin de
connaître l'emplacement du stand de légumes. Il lui suffit de demander au point d'information : "Où sont les légumes
aujourd'hui ?". Le point d'information maintiendra toujours une carte à jour et le guidera vers un stand de légumes
ouvert et disponible.

---

## 7.2. Les Services Kubernetes : L'Annuaire du Cluster

### La Théorie : Une abstraction stable et un load-balancer intégré

Un Service Kubernetes est un objet qui fournit une **abstraction réseau** au-dessus d'un groupe de Pods. Concrètement,
il fait deux choses :

1. **Il obtient une adresse IP virtuelle et stable** (appelée `ClusterIP`) et un nom DNS interne au cluster. Cette
   adresse et ce nom, eux, **ne changent jamais** pendant toute la vie du Service.
2. **Il surveille en permanence un groupe de Pods** (via un `selector`) et distribue automatiquement le trafic qui lui
   est destiné vers l'un des Pods sains de ce groupe. Il agit comme un **équilibreur de charge (load-balancer)**
   interne.

Un Service n'est pas un processus, ce n'est pas quelque chose qui "tourne". C'est une configuration réseau, une règle de
routage permanente, gérée par `kube-proxy` sur chaque nœud du cluster.

## 7.4. Sélecteurs de Labels : Le Ciment entre Service et Pods

### Comment le "Point d'Information" sait-il qui sont les "vendeurs de légumes" ?

La magie qui lie un Service à un groupe de Pods repose sur un mécanisme simple et puissant : les **Labels** et les *
*Selectors**.

* **Labels :** Ce sont des étiquettes (paires clé/valeur) que vous pouvez attacher à n'importe quel objet Kubernetes, en
  particulier les Pods. C'est comme mettre un panneau "Vente de Légumes" sur tous les stands concernés. Vous pouvez en
  mettre plusieurs : `app: backend`, `env: production`, `tier: database`...
* **Selector :** C'est la règle que le Service utilise pour trouver les Pods qu'il doit cibler. Le Service dit : "Je
  m'intéresse à tous les Pods qui ont l'étiquette `app: backend`".

C'est ce découplage qui est si puissant. Le Service se fiche de savoir combien il y a de Pods, comment ils s'appellent,
ou où ils tournent. Il se contente de chercher les Pods qui correspondent à son `selector`.

```plantuml
@startuml
!theme plain
title "Liaison Service -> Pods via Labels et Selectors"

package "Service 'backend-svc'" {
  component "IP: 10.96.10.20\nDNS: backend-svc" as Svc
  note bottom
    selector:
      app: backend
  end note
}

package "Pods" {
  node "Pod 1\nIP: 10.1.1.2" as P1 {
    label "app: backend"
  }
  node "Pod 2\nIP: 10.1.2.3" as P2 {
    label "app: backend"
  }
  node "Pod 3\nIP: 10.1.1.5" as P3 {
    label "app: frontend"
  }
}

actor "Frontend Pod" as Front
Front -down-> Svc : "Requête vers http://backend-svc"
Svc ..> P1 : "redirige vers"
Svc ..> P2 : "redirige vers"

note right of Svc
  Le Service reçoit la requête
  et la transfère à P1 ou P2
  car ils correspondent au sélecteur.
  P3 est ignoré.
end note

@enduml
```

---

## 7.3. Types de Services : Les Ponts vers le Monde

Kubernetes propose plusieurs types de Services, chacun répondant à un besoin d'exposition différent.

### A. `ClusterIP` (le ponton privé)

* **C'est le type par défaut.**
* **Rôle :** Exposer le Service sur une adresse IP **interne** au cluster.
* **Cas d'usage :** Communication entre services à l'intérieur du cluster (ex: un front-end qui parle à un back-end, un
  back-end qui parle à une base de données). C'est le cas le plus courant. Le Service n'est **pas accessible** depuis
  l'extérieur du cluster.

### B. `NodePort` (le ferry public)

* **Rôle :** Exposer le Service sur un port statique (entre 30000 et 32767) sur l'adresse IP de **chaque nœud** du
  cluster.
* **Comment ça marche :** Kubernetes ouvre un port sur toutes vos machines (Workers et Masters). Toute requête arrivant
  sur `http://<IP_DU_NOEUD>:<NodePort>` est ensuite routée vers l'IP interne (`ClusterIP`) du Service, qui la transfère
  à un Pod.
* **Cas d'usage :** Pour des tests rapides, des démos, ou quand vous n'avez pas de load-balancer externe. Ce n'est *
  *généralement pas recommandé pour la production** car cela vous lie aux adresses IP de vos nœuds.

### C. `LoadBalancer` (l'aéroport international)

* **Rôle :** Exposer le Service en utilisant un **équilibreur de charge externe** fourni par votre hébergeur cloud (AWS,
  GCP, Azure...).
* **Comment ça marche :** Quand vous créez un service de type `LoadBalancer`, Kubernetes parle à l'API de votre
  fournisseur de cloud et lui demande de provisionner un vrai Load Balancer (un ELB sur AWS, un GLB sur GCP...). Ce
  load-balancer externe obtient une adresse IP publique et route le trafic vers le `NodePort` de vos nœuds.
* **Cas d'usage :** Le moyen **standard et recommandé** pour exposer une application à Internet en production dans un
  environnement cloud.

<warning>
Le type `LoadBalancer` ne fonctionnera sur votre cluster local (Minikube, Kind) que si vous installez un contrôleur additionnel comme MetalLB. Pour nos exercices, nous utiliserons `ClusterIP` et `NodePort`.
</warning>

---

## TP de Fin de Module : Déployer une Application Front-End / Back-End

Mettons en pratique ces concepts en déployant une application simple à deux niveaux.

**Votre mission :**

1. **Étape 1 : Le Back-End**
    * Créez un Deployment pour un service back-end. Utilisez l'image `paulbouwer/hello-kubernetes:1.10`. Il écoute sur
      le port 8080.
    * Le Deployment s'appellera `backend-deploy`, aura 2 répliques, et ses Pods auront le label `app: backend`.
    * Créez un Service de type **`ClusterIP`** nommé `backend-svc`.
    * Ce Service doit utiliser un `selector` pour cibler les Pods `app: backend`.
    * Il doit exposer le port `80` du service et le rediriger vers le `targetPort` `8080` des Pods.

2. **Étape 2 : Le Front-End et la connexion**
    * Créez un Deployment pour un service front-end. Utilisez l'image `nginx:alpine`.
    * Ce Deployment s'appellera `frontend-deploy` et aura 1 réplique.
    * Entrez dans le conteneur du Pod front-end et prouvez que vous pouvez communiquer avec le back-end en utilisant son
      nom de Service DNS (`backend-svc`). Utilisez `curl`.

3. **Étape 3 : Exposition au monde extérieur**
    * Créez un Service de type **`NodePort`** nommé `frontend-svc`.
    * Ce Service doit cibler les Pods de votre déploiement front-end (vous devrez leur ajouter un label, par ex.
      `app: frontend`).
    * Il doit exposer le port `80` de Nginx.
    * Trouvez le `NodePort` qui lui a été assigné et accédez à votre front-end Nginx depuis le navigateur de votre
      machine hôte.

### Correction TP de Fin de Module {collapsible="true"}

<procedure title="Création des manifestes et application">

**Étape 1 : Fichier `backend.yml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend-container
          image: paulbouwer/hello-kubernetes:1.10
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80         # Port du service
      targetPort: 8080   # Port du conteneur
```

**Étape 2 : Fichier `frontend.yml` (sans le service pour l'instant)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend-container
          image: nginx:alpine
          ports:
            - containerPort: 80
```

**Application des manifestes**

```bash
kubectl apply -f backend.yml
kubectl apply -f frontend.yml
```

**Vérification de la communication interne**

```bash
# Trouver le nom du Pod frontend
kubectl get pods -l app=frontend

# Entrer dans le Pod (remplacez le nom par le vôtre)
kubectl exec -it frontend-deploy-xxxxxxxx-yyyyy -- sh

# Dans le shell du conteneur, utiliser curl pour appeler le backend via son service
# Le DNS interne de Kubernetes résout 'backend-svc' en son ClusterIP
/ # apk add --no-cache curl
/ # curl http://backend-svc
```

La commande `curl` doit retourner le message de l'application "Hello Kubernetes!".

**Étape 3 : Ajouter le service `NodePort` au fichier `frontend.yml` et l'appliquer**

```yaml
# ... (partie Deployment du frontend.yml) ...
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      # nodePort: 30080 # Optionnel: on peut le fixer ou laisser K8s choisir
```

Réappliquez le fichier : `kubectl apply -f frontend.yml`

**Vérification de l'accès externe**

```bash
# Obtenir le NodePort assigné
kubectl get service frontend-svc
# NAME           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# frontend-svc   NodePort   10.100.200.34   <none>        80:3XXXX/TCP   1m

# Pour Minikube
minikube service frontend-svc
# Cela ouvrira directement le navigateur à la bonne URL.

# Pour Docker Desktop ou Kind
# Accédez à http://localhost:3XXXX (remplacez par le port trouvé)
```

Vous devriez voir la page d'accueil de Nginx "Welcome to nginx!".
</procedure>

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Un de vos Pods back-end est recréé et obtient une nouvelle adresse IP. Comment le Service `backend-svc` qui le
   cible réagit-il ?**
   a) Le Service doit être redémarré manuellement.
   b) Le Service met à jour automatiquement sa liste de points de terminaison (endpoints) pour inclure la nouvelle IP du
   Pod et supprimer l'ancienne.
   c) Le Service plante car il ne trouve plus l'ancienne IP.
   d) Il faut mettre à jour le manifeste du Service avec la nouvelle IP du Pod.

2. **Vous voulez exposer une base de données PostgreSQL pour qu'elle ne soit accessible QUE par d'autres applications à
   l'intérieur de votre cluster. Quel type de Service est le plus approprié ?**
   a) `NodePort`
   b) `LoadBalancer`
   c) `ExternalName`
   d) `ClusterIP`

3. **Quel mécanisme est utilisé pour lier un Service à un groupe de Pods ?**
   a) Le nom des Pods.
   b) Les `annotations` des Pods.
   c) Un `selector` dans le Service qui correspond aux `labels` des Pods.
   d) Le Service cible automatiquement tous les Pods dans le même `namespace`.

**Questions Ouvertes :**

4. Expliquez la différence entre `port` et `targetPort` dans la définition des ports d'un Service.
5. Pourquoi l'utilisation du type `NodePort` est-elle souvent déconseillée pour des applications en production
   accessibles sur Internet ?

---

## Conclusion

Vous avez construit vos premiers ponts ! Vous comprenez maintenant le rôle vital du **Service Kubernetes** pour
découpler la logique réseau de la vie chaotique des Pods. Vous savez comment créer un réseau interne fiable avec
`ClusterIP` et comment percer un trou contrôlé vers le monde extérieur avec `NodePort`. Le duo **Labels/Selectors** est
devenu votre outil de prédilection pour organiser et connecter vos ressources.

Nos applications peuvent maintenant communiquer et être (simplement) exposées. Mais il reste des questions importantes :
comment gérer les fichiers de configuration ? Comment fournir des mots de passe et des clés d'API de manière sécurisée ?
C'est ce que nous allons découvrir dans le prochain module en explorant les **ConfigMaps** et les **Secrets**, les
équivalents Kubernetes de ce que nous avons vu dans Swarm.

### Suggestions de Projets pour Pratiquer

* **Débutant : Service sans sélecteur**
    * **Description :** Créez un Service qui pointe vers une ressource externe à votre cluster (par exemple, une API
      publique comme `api.github.com`).
    * **Piste Technique :** Créez un Service de type `ExternalName`. Ce type de service n'a pas de sélecteur. À la
      place, il a un champ `externalName` qui contient un nom de domaine. À l'intérieur de votre cluster, toute requête
      vers le DNS de ce service sera résolue en un CNAME vers le nom de domaine externe. C'est un moyen de créer un
      alias interne pour un service externe.

* **Intermédiaire : Service multi-ports**
    * **Description :** Déployez une application qui expose plusieurs ports (par exemple, un port pour l'API HTTP et un
      autre pour les métriques d'administration). Exposez ces deux ports via un seul Service.
    * **Piste Technique :** L'image `nginx` expose le port 80. Vous pourriez utiliser une image comme `traefik/whoami`
      qui expose aussi un port 80. Déployez-la. La section `ports` dans la spec du Service est une liste. Vous pouvez y
      définir plusieurs blocs `port`/`targetPort`, chacun avec un `name` unique (ex: `http`, `admin`).

* **Avancé : Déboguer un Service qui ne fonctionne pas**
    * **Description :** C'est un exercice de diagnostic. Déployez volontairement une application avec une erreur de
      configuration et trouvez la source du problème.
    * **Piste Technique :** Créez un Deployment avec un Pod ayant le label `app: my-app`. Créez un Service avec un
      sélecteur `app: my-application` (notez la faute de frappe). Le service ne trouvera aucun Pod. Utilisez
      `kubectl describe service <nom_du_service>` et `kubectl get endpoints <nom_du_service>` pour voir que la liste
      des "endpoints" (les IP des Pods ciblés) est vide. Corrigez le label ou le sélecteur pour résoudre le problème.