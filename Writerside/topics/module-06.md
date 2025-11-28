# Module 6 : Objets Fondamentaux de Kubernetes : Pods et Deployments

Bienvenue dans le cœur du réacteur Kubernetes ! Dans le module précédent, nous avons assemblé notre cluster. C'est notre
scène de théâtre, prête et éclairée. Mais une scène vide n'a que peu d'intérêt. Il nous faut des acteurs, des metteurs
en scène, et une pièce à jouer.

Ce module vous présente les acteurs principaux de la pièce Kubernetes. Vous allez découvrir le **Pod**, le plus petit
personnage, l'atome de notre univers. Puis vous rencontrerez son manager, le **ReplicaSet**, et enfin le grand metteur
en scène, le **Deployment**. Comprendre la relation entre ces trois objets est la clé pour déployer n'importe quelle
application stateless dans Kubernetes. C'est ici que la théorie se transforme en pratique concrète.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Définir** ce qu'est un Pod et expliquer son rôle en tant qu'unité de déploiement atomique.
* **Créer** et **gérer** le cycle de vie de Pods simples en utilisant `kubectl` et des fichiers manifestes YAML.
* **Expliquer** le rôle d'un ReplicaSet pour garantir la disponibilité des Pods.
* **Utiliser** un Deployment pour gérer de manière déclarative le déploiement et la mise à jour d'applications
  stateless.
* **Effectuer** une mise à jour (rolling update) et un rollback d'une application via un Deployment.

### Notions Abordées et Compétences du REAC

Ce module couvre les objets K8s les plus courants et les plus essentiels pour un développeur.

* **Notions :** Pod, Conteneur, Manifeste YAML, `kubectl apply`, ReplicaSet, Boucle de réconciliation, Deployment,
  Application Stateless, Rolling Update, Rollback.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Déployer un composant applicatif (ex: un
      microservice) dans un cluster Kubernetes en respectant les standards de l'industrie.
    * **CCP4 - Participer à la gestion du cycle de vie d'une application :** Utiliser les objets Kubernetes appropriés
      pour automatiser le déploiement, la mise à l'échelle et la mise à jour d'une application.

---

## 6.1. Les Pods : L'Unité Atomique de Déploiement

### Le Problème : Un conteneur, c'est bien, mais parfois insuffisant

Dans Docker, l'unité de base est le conteneur. C'est simple et efficace. Mais parfois, on a besoin de faire tourner des
processus très étroitement liés, qui doivent partager des ressources comme le réseau ou le stockage. Par exemple, une
application principale et un petit "assistant" (un side-car) qui récupère ses logs. Avec Docker, il faudrait des
configurations réseau complexes pour les faire communiquer.

**Comment peut-on regrouper des conteneurs qui sont inséparables, comme s'ils tournaient sur la même "mini-machine"
virtuelle ?**

C'est là que Kubernetes introduit le concept de **Pod**. L'analogie est celle de la **gousse de petits pois** (en
anglais, "pea pod"). Les petits pois (les conteneurs) sont distincts, mais ils partagent la même gousse (le Pod). Ils
sont toujours ensemble, partagent le même environnement et le même cycle de vie.

### La Théorie : Les propriétés d'un Pod

Un Pod est la plus petite unité de déploiement que l'on peut créer et gérer dans Kubernetes. C'est une abstraction
au-dessus du conteneur.

Un Pod possède les caractéristiques suivantes :

* **Il contient un ou plusieurs conteneurs.** Le cas le plus courant (95% du temps) est un Pod avec un seul conteneur.
* **Réseau partagé :** Tous les conteneurs d'un même Pod partagent la même adresse IP et le même espace de ports. Ils
  peuvent communiquer entre eux via `localhost`.
* **Stockage partagé :** On peut définir des volumes qui sont partagés entre tous les conteneurs du Pod.
* **Cycle de vie partagé :** Quand on crée un Pod, tous ses conteneurs sont créés ensemble. Quand on le supprime, ils
  sont tous supprimés ensembles.
* **Éphémère :** C'est un point **CRUCIAL**. Un Pod est mortel. Il ne sera jamais "réparé" ou "déplacé". S'il meurt, il
  est mort. Il ne faut **jamais** créer de Pod manuellement en production, car s'il disparaît, personne ne le
  remplacera.

```plantuml
@startuml
!theme plain

frame "Pod" {
  component "Conteneur A\n(Application)" as C_A
  component "Conteneur B\n(Sidecar de logs)" as C_B

  folder "Espace Réseau Partagé" as Net {
    portin "IP: 10.1.2.3"
  }
  folder "Volume Partagé" as Vol

  C_A -- Net : "localhost"
  C_B -- Net : "localhost"
  C_A <-- Vol
  C_B --> Vol
}

note right of Pod
  - Unité atomique
  - Éphémère / Mortel
end note

@enduml
```

---

## 6.2. Gestion des Pods : L'Art du Manifeste YAML

### Le Problème : Comment décrire nos souhaits au cluster ?

Nous voulons créer un Pod. Comment formuler notre demande de manière structurée pour que l'API Server de Kubernetes la
comprenne ?

En Kubernetes, on n'utilise quasiment jamais de longues commandes impératives (comme `docker run` avec 20 options). On
privilégie une approche **déclarative**. On décrit l'état final que l'on souhaite atteindre dans un fichier, et on
demande à Kubernetes de faire en sorte que la réalité corresponde à ce fichier. Ces fichiers de description sont appelés
des **manifestes**, et ils sont écrits en **YAML**.

### La Théorie : La structure d'un manifeste Kubernetes

Un manifeste YAML pour un objet Kubernetes contient toujours 4 champs principaux au premier niveau :

1. `apiVersion` : La version de l'API Kubernetes à utiliser pour créer cet objet (ex: `v1` pour les Pods).
2. `kind` : Le type d'objet que l'on veut créer (ex: `Pod`, `Deployment`, `Service`).
3. `metadata` : Les informations pour identifier l'objet (son `name`, des `labels` pour le catégoriser, etc.).
4. `spec` (spécifications) : C'est le cœur du manifeste. C'est ici qu'on décrit l'**état désiré** de l'objet (ex: pour
   un Pod, la liste des conteneurs, leurs images, les ports, etc.).

**Exemple : Manifeste pour un Pod Nginx simple**
`nginx-pod.yml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: webserver
spec:
  containers:
    - name: nginx-container
      image: nginx:1.21
      ports:
        - containerPort: 80
```

Pour appliquer ce manifeste, on utilise la commande `kubectl apply -f <nom_du_fichier>`.

### Exercice 1 : Créer et inspecter votre premier Pod

1. Créez un fichier `my-first-pod.yml` qui décrit un Pod nommé `hello-k8s`.
2. Ce Pod doit contenir un unique conteneur nommé `hello-container`.
3. Le conteneur doit utiliser l'image `paulbouwer/hello-kubernetes:1.10`.
4. Appliquez ce manifeste pour créer le Pod.
5. Vérifiez que le Pod est bien en cours d'exécution (`Running`).
6. Supprimez le Pod.

#### Correction exercice 1 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créer le fichier `my-first-pod.yml` :**
   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: hello-k8s
   spec:
     containers:
       - name: hello-container
         image: paulbouwer/hello-kubernetes:1.10
   ```

2. **Appliquer le manifeste :**
   ```bash
   kubectl apply -f my-first-pod.yml
   ```
   *Sortie attendue : `pod/hello-k8s created`*

3. **Vérifier le statut du Pod :**
   ```bash
   kubectl get pods
   # ou pour plus de détails : kubectl describe pod hello-k8s
   ```
   Attendez que le statut passe de `ContainerCreating` à `Running`.

4. **(Optionnel) Accéder au Pod :** Pour voir le résultat, on peut utiliser le "port-forwarding", qui crée un tunnel
   direct vers le Pod.
   ```bash
   # L'application dans ce conteneur écoute sur le port 8080
   kubectl port-forward pod/hello-k8s 9090:8080
   ```
   Ouvrez maintenant votre navigateur sur `http://localhost:9090`. Vous devriez voir la page de l'application !

5. **Supprimer le Pod :**
   ```bash
   kubectl delete -f my-first-pod.yml
   # ou
   # kubectl delete pod hello-k8s
   ```
   *Sortie attendue : `pod "hello-k8s" deleted`*

</procedure>

---

## 6.3. ReplicaSets : Le Gardien de vos Pods

### Le Problème : Les Pods sont mortels !

Nous venons de voir que si un Pod est supprimé ou s'il plante, il ne revient jamais. Si le nœud sur lequel il tourne
tombe en panne, le Pod disparaît avec lui. C'est inacceptable pour une application en production.

**Comment s'assurer qu'il y a *toujours* un certain nombre de copies (répliques) d'un Pod qui tournent dans le cluster ?
**

C'est le rôle du **ReplicaSet**. Imaginez un **gardien de phare**. Son unique mission est de s'assurer que la lumière du
phare (le Pod) est toujours allumée. Si l'ampoule grille, il ne la répare pas. Il jette l'ampoule grillée (le Pod mort)
et en met immédiatement une nouvelle (un nouveau Pod) à la place. Si on lui dit qu'il faut 3 lumières, il s'assurera qu'
il y a toujours 3 ampoules qui fonctionnent. C'est un contrôleur qui exécute une **boucle de réconciliation**.

### La Théorie : Le lien entre ReplicaSet et Pods

Un ReplicaSet est défini par trois choses principales dans sa `spec` :

1. `replicas` : Le nombre de Pods qu'il doit maintenir en vie.
2. `selector` : Un ensemble de `labels` qui lui permettent d'identifier les Pods qu'il doit gérer.
3. `template` : Un modèle de Pod. C'est la "recette" qu'il utilisera pour créer de nouveaux Pods quand c'est nécessaire.

<warning>
**En pratique, on ne crée presque jamais de ReplicaSet manuellement.** Pourquoi ? Parce qu'un objet de plus haut niveau, le Deployment, s'en occupe pour nous de manière beaucoup plus intelligente. Il est juste essentiel de comprendre son rôle.
</warning>

---

## 6.4. Deployments : Le Metteur en scène

### Le Problème : Mettre à jour, c'est compliqué

Le ReplicaSet est super pour maintenir un nombre stable de Pods. Mais que se passe-t-il quand on veut mettre à jour
l'image de notre application ? On devrait créer un nouveau ReplicaSet avec la nouvelle image, puis manuellement réduire
la taille de l'ancien ReplicaSet tout en augmentant celle du nouveau... C'est complexe et risqué.

**Comment gérer le cycle de vie complet d'une application stateless : déploiement initial, mise à jour, et retour en
arrière (rollback), de manière simple et déclarative ?**

C'est le rôle du **Deployment**. C'est l'objet que vous utiliserez 99% du temps pour déployer vos applications. Le
Deployment est le **metteur en scène** de notre pièce de théâtre. Il ne gère pas les acteurs (Pods) directement. Il
donne des ordres à ses assistants (ReplicaSets) qui, eux, gèrent les acteurs.

### La Théorie : La relation Deployment -> ReplicaSet -> Pod

Le Deployment est un contrôleur qui gère des ReplicaSets. Voici comment se déroule une mise à jour :

1. **État initial :** Vous avez un Deployment qui gère un ReplicaSet A, qui lui-même gère 3 Pods avec l'image `v1`.
2. **Mise à jour :** Vous modifiez le manifeste de votre Deployment pour utiliser l'image `v2` et vous faites
   `kubectl apply`.
3. **Le Deployment réagit :** Il ne touche pas au ReplicaSet A. Il crée un **nouveau** ReplicaSet B, avec un objectif de
   répliques à 0 pour commencer.
4. **Rolling Update :** Le Deployment orchestre une transition en douceur :
    * Il augmente le nombre de répliques de B à 1 (un Pod `v2` est créé).
    * Il diminue le nombre de répliques de A à 2 (un Pod `v1` est détruit).
    * Il répète ce processus jusqu'à ce que le ReplicaSet B ait 3 Pods `v2` et le ReplicaSet A en ait 0.
5. **État final :** Le ReplicaSet B est maintenant le seul actif. L'ancien ReplicaSet A est conservé (avec 0 réplique)
   pour permettre un éventuel rollback.

```plantuml
@startuml
!theme plain
title "Relation Deployment -> ReplicaSet -> Pod"

rectangle "Deployment ('my-app')" as Dep {
  rectangle "ReplicaSet A ('v1')" as RS_A {
    rectangle "Pod 1"
    rectangle "Pod 2"
    rectangle "Pod 3"
  }
  note right: Gère les ReplicaSets
}

note right of Dep
  Lors d'une mise à jour vers v2,
  le Deployment va créer un
  **ReplicaSet B ('v2')**
  et orchestrer la transition.
end note

@enduml
```

---

## TP de Fin de Module : Déployer, Mettre à Jour et "Roller" en Arrière une Application Web

Mettons tout cela en pratique avec un TP complet.

**Votre mission :**

1. **Étape 1 : Déploiement initial**
    * Créez un fichier manifeste `webapp-deployment.yml`.
    * Définissez un objet de type `Deployment` nommé `webapp`.
    * Il doit gérer 3 répliques (`replicas: 3`).
    * Le template de Pod doit avoir le label `app: webapp`. Le `selector` du Deployment doit correspondre à ce label.
    * Le conteneur doit utiliser l'image `nginx:1.20` et exposer le port 80.
    * Appliquez ce manifeste.

2. **Étape 2 : Vérification**
    * Vérifiez que le Deployment, le ReplicaSet et les 3 Pods ont bien été créés.

3. **Étape 3 : Mise à jour**
    * Modifiez votre fichier `webapp-deployment.yml` pour utiliser l'image `nginx:1.21`.
    * Réappliquez le manifeste.
    * Observez le statut du déploiement en direct avec `kubectl rollout status deployment/webapp` et listez les Pods
      pendant la mise à jour pour voir le changement.

4. **Étape 4 : Rollback**
    * Imaginez que la version `1.21` a un bug.
    * Regardez l'historique des déploiements.
    * Annulez la dernière mise à jour pour revenir à la version `1.20`.

### Correction TP de Fin de Module {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Étape 1 : Créer `webapp-deployment.yml` et déployer**
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: webapp
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: webapp
     template:
       metadata:
         labels:
           app: webapp
       spec:
         containers:
           - name: nginx
             image: nginx:1.20
             ports:
               - containerPort: 80
   ```
   Commande de déploiement :
   ```bash
   kubectl apply -f webapp-deployment.yml
   ```

2. **Étape 2 : Vérifier**
   ```bash
   # Vérifier le Deployment
   kubectl get deployments

   # Vérifier le ReplicaSet (vous devriez en voir un)
   kubectl get replicasets

   # Vérifier les Pods (vous devriez en voir trois)
   kubectl get pods -l app=webapp # On filtre par label
   ```

3. **Étape 3 : Mettre à jour**
    * Modifiez la ligne `image: nginx:1.20` en `image: nginx:1.21` dans votre fichier YAML.
    * Réappliquez :
      ```bash
      kubectl apply -f webapp-deployment.yml
      ```
    * Pendant que ça tourne, dans un autre terminal :
      ```bash
      # Suivre le statut
      kubectl rollout status deployment/webapp

      # Observer les Pods qui changent
      kubectl get pods
      ```
      Vous verrez les anciens Pods en `Terminating` et les nouveaux en `ContainerCreating` puis `Running`.
      Une fois terminé, `kubectl get replicasets` montrera deux ReplicaSets : l'ancien à 0 réplique, le nouveau à 3.

4. **Étape 4 : Rollback**
    * Voir l'historique :
      ```bash
      kubectl rollout history deployment/webapp
      ```
      Vous verrez deux révisions.
    * Annuler la mise à jour :
      ```bash
      kubectl rollout undo deployment/webapp
      ```
    * Vérifiez à nouveau l'historique et les Pods. Vous verrez que Kubernetes a orchestré un retour à l'état précédent
      en réutilisant l'ancien ReplicaSet. Les Pods tournent à nouveau avec l'image `nginx:1.20`.

</procedure>

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quelle est la relation correcte entre les objets Kubernetes ?**
   a) Un Pod gère plusieurs Deployments.
   b) Un Deployment gère un ou plusieurs ReplicaSets, qui gèrent plusieurs Pods.
   c) Un ReplicaSet gère des Deployments.
   d) Un Pod et un ReplicaSet sont des objets indépendants.

2. **Vous voulez créer un Pod manuellement en production pour une tâche critique. Est-ce une bonne idée ?**
   a) Oui, c'est la méthode la plus directe.
   b) Non, car un Pod est éphémère et ne sera pas redémarré automatiquement en cas de défaillance.
   c) Oui, mais seulement si le nœud est très stable.
   d) Non, car les Pods manuels ne peuvent pas accéder au réseau.

3. **Quelle commande utiliseriez-vous pour voir l'avancement d'une mise à jour d'un Deployment nommé `api-server` ?**
   a) `kubectl get logs deployment/api-server`
   b) `kubectl describe deployment/api-server`
   c) `kubectl rollout status deployment/api-server`
   d) `kubectl update progress deployment/api-server`

**Questions Ouvertes :**

4. Expliquez avec vos propres mots ce que le champ `template` dans la `spec` d'un Deployment ou d'un ReplicaSet
   représente.
5. Décrivez ce qui se passe si vous avez un Deployment avec 3 répliques, et que vous supprimez manuellement un de ses
   Pods avec `kubectl delete pod ...`.

---

## Conclusion

Vous avez manipulé les objets les plus fondamentaux de Kubernetes ! Vous savez maintenant que le **Pod** est l'unité d'
exécution de base, mais qu'il est trop fragile pour être utilisé seul. Vous comprenez que le **Deployment** est votre
principal outil de travail, le chef d'orchestre qui, via ses **ReplicaSets**, garantit que votre application est non
seulement en cours d'exécution, mais qu'elle peut aussi être mise à jour et restaurée de manière fiable et sans
interruption.

Maintenant que nos applications tournent dans des Pods gérés par des Deployments, une question cruciale se pose :
comment les rendre accessibles ? Un Pod a une adresse IP, mais elle est interne au cluster et change à chaque fois qu'il
est recréé. Comment le monde extérieur, ou même les autres services du cluster, peuvent-ils parler à notre application
de manière stable ? C'est le défi que nous relèverons dans le prochain module en découvrant l'objet **Service**.

### Suggestions de Projets pour Pratiquer

* **Débutant : Déployer différentes applications**
    * **Description :** Créez des fichiers de déploiement pour différentes applications simples.
    * **Piste Technique :** Créez un `httpd-deployment.yml` pour déployer le serveur web Apache (image `httpd`). Créez
      un `redis-deployment.yml` pour déployer une base de données Redis (image `redis:alpine`). Jouez avec le nombre de
      répliques.

* **Intermédiaire : Pod multi-conteneurs (Sidecar)**
    * **Description :** Créez un Pod qui contient deux conteneurs : un conteneur Nginx qui sert une page web, et un
      conteneur "sidecar" qui met à jour cette page toutes les 10 secondes.
    * **Piste Technique :** Dans la `spec` de votre Pod, la section `containers` est une liste. Créez deux entrées. Le
      premier est `nginx`. Le second peut être une image `busybox` avec une `command` qui exécute
      `while true; do echo "Hello from sidecar at $(date)" > /mnt/html/index.html; sleep 10; done`. Vous devrez aussi
      définir un `volume` de type `emptyDir` dans la `spec` du Pod et le monter (`volumeMounts`) dans les deux
      conteneurs pour qu'ils puissent partager le fichier `index.html`.

* **Avancé : Explorer les stratégies de déploiement**
    * **Description :** Modifiez votre `webapp-deployment.yml` pour explorer différentes stratégies de mise à jour.
    * **Piste Technique :** Dans la `spec` du Deployment, ajoutez une section `strategy`. Essayez le type `Recreate` (
      qui coupe tout avant de relancer, à éviter en production) et observez la différence. Pour le type
      `RollingUpdate` (par défaut), jouez avec les paramètres `maxUnavailable` et `maxSurge` pour contrôler finement la
      vitesse et le nombre de Pods en cours pendant une mise à jour.