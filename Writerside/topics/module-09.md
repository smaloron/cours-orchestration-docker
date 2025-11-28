# Module 9 : Persistance des Données et Applications Stateful dans Kubernetes

Jusqu'à présent, nous avons traité nos Pods comme du bétail ("cattle") : s'ils sont malades, on les remplace sans état
d'âme. C'est parfait pour des serveurs web ou des microservices qui n'ont pas de mémoire (stateless). Mais que se
passe-t-il quand on veut déployer une base de données ? Un broker de messages ? Une application qui écrit des fichiers
sur le disque ?

Ces applications sont des animaux de compagnie ("pets") : elles ont une identité, un état, et on ne peut pas simplement
les remplacer par un clone. Si nous déployons une base de données PostgreSQL dans un Pod standard et que ce Pod est
recréé, toutes nos données disparaissent. C'est la recette du désastre.

Ce module s'attaque au défi de la persistance des données. Nous allons découvrir comment Kubernetes fournit un système
de stockage puissant et abstrait, permettant à nos applications de conserver leurs données précieuses même lorsque les
Pods vont et viennent. Nous explorerons également l'outil conçu spécialement pour nos "animaux de compagnie" : le *
*StatefulSet**.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** la différence entre une application stateless et stateful et les défis associés.
* **Comprendre** le modèle de stockage de Kubernetes basé sur les PersistentVolumes (PV) et PersistentVolumeClaims (
  PVC).
* **Provisionner** dynamiquement du stockage en utilisant une StorageClass.
* **Monter** un volume persistant dans un Pod pour y stocker des données.
* **Déployer** une application stateful simple (comme une base de données) en utilisant un StatefulSet.

### Notions Abordées et Compétences du REAC

Ce module est fondamental pour gérer des applications complètes et non triviales.

* **Notions :** Stateless vs. Stateful, Volume, `emptyDir`, `hostPath`, PersistentVolume (PV), PersistentVolumeClaim (
  PVC), StorageClass, Provisionnement Dynamique, StatefulSet.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP2 - Concevoir et développer la persistance des données :** Mettre en œuvre une stratégie de stockage pérenne
      pour la couche de données d'une application déployée sur Kubernetes.
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Déployer et configurer des composants
      d'infrastructure stateful (bases de données, brokers) dont dépendent les microservices stateless.

---

## 9.1. Volumes Kubernetes : Une première approche du stockage

### Le problème : Le disque dur éphémère du Pod

Par défaut, le système de fichiers d'un conteneur est éphémère. Il vit et meurt avec le conteneur. Kubernetes étend ce
concept : le système de fichiers d'un Pod est lié à la vie du Pod. Si le Pod est supprimé, ses données le sont aussi.

**Comment peut-on avoir un espace de stockage dont la durée de vie est indépendante de celle du Pod ?**

Kubernetes introduit le concept de **Volume**. Un Volume Kubernetes est simplement un répertoire, potentiellement avec
des données, qui est accessible aux conteneurs d'un Pod. La particularité est que la durée de vie du Volume est liée à
celle du Pod, mais pas à celle des conteneurs. Si un conteneur plante et redémarre, le Volume est toujours là, intact.

Il existe de nombreux types de volumes, mais deux types simples illustrent bien le concept :

* `emptyDir` : Un volume vide créé à la naissance du Pod et détruit à sa mort. Utile pour partager des fichiers entre
  conteneurs d'un même Pod.
* `hostPath` : Un volume qui monte un répertoire de la machine hôte (le Node) directement dans le Pod.
  <warning>
  `hostPath` est puissant mais **dangereux**. Il lie votre Pod à un nœud spécifique et peut créer des failles de sécurité. À n'utiliser qu'avec une extrême précaution !
  </warning>

Ces volumes simples résolvent le problème du redémarrage de conteneur, mais pas celui du redémarrage du Pod. Si le Pod
est recréé sur un autre nœud, le `hostPath` ne le suivra pas. Il nous faut une solution plus robuste.

---

## 9.2. PersistentVolumes (PV) et PersistentVolumeClaims (PVC) : La Grande Déclaration

### L'Histoire : Réserver une salle de réunion

Imaginez que vous êtes un développeur dans une grande entreprise. Vous avez besoin d'une salle de réunion (d'un espace
de stockage). Vous ne voulez pas savoir où elle se trouve, quel est son numéro, ou comment elle est équipée. Vos besoins
sont simples : "J'ai besoin d'une salle pour 10 personnes, avec un vidéoprojecteur, pour 2 heures".

Le système de Kubernetes fonctionne sur une séparation des rôles similaire :

1. **L'Administrateur du Cluster (l'Office Manager) :** Il connaît toutes les salles disponibles (les disques durs, les
   partages NFS, les volumes cloud...). Il les référence dans Kubernetes en créant des objets **PersistentVolume (PV)**.
   Un PV est un "morceau de stockage" qui existe dans le cluster, avec ses caractéristiques (taille, vitesse, type...).
2. **Le Développeur (Vous) :** Vous ne parlez pas aux PV directement. Vous exprimez votre besoin en créant un objet *
   *PersistentVolumeClaim (PVC)**. Le PVC est votre demande : "Je réclame (claim) 10 Gigaoctets de stockage rapide".

Kubernetes va alors jouer le rôle d'agent immobilier : il va regarder votre demande (PVC) et trouver une salle
disponible (PV) qui correspond à vos critères. Une fois qu'il a trouvé une correspondance, il "lie" (bind) le PV au PVC.
À partir de ce moment, ce PV vous est réservé.

### La Théorie : Le cycle de vie PV/PVC

1. **Provisionnement (Provisioning) :** L'admin crée des PVs (ou, comme nous le verrons, ils sont créés
   automatiquement).
2. **Demande (Claiming) :** Le développeur crée un PVC pour demander du stockage.
3. **Liaison (Binding) :** Kubernetes trouve un PV compatible et le lie au PVC. Le statut des deux passe à `Bound`.
4. **Utilisation (Using) :** Le développeur peut maintenant utiliser son PVC comme un volume dans la définition de son
   Pod. Le Pod consomme la "demande", pas le "volume physique" directement.
5. **Libération (Releasing) :** Quand le développeur supprime le PVC, le PV est libéré.
6. **Récupération (Reclaiming) :** Selon sa politique, le PV peut être conservé (`Retain`), recyclé (`Recycle`) ou
   supprimé (`Delete`).

```plantuml
@startuml
!theme plain
title "Interaction PV, PVC et Pod"

cloud "Stockage Externe (NFS, Cloud...)" as Storage

package "Cluster Kubernetes" {
  
  node "Administrateur" {
    component "PersistentVolume (PV)\n100Gi, slow" as PV1
    component "PersistentVolume (PV)\n50Gi, fast" as PV2
    PV1 ..> Storage
    PV2 ..> Storage
  }
  
  node "Développeur" {
    component "PersistentVolumeClaim (PVC)\n'Demande 10Gi, fast'" as PVC
    component "Pod"
  }
  
  PVC ..> PV2 : "lie (binds)"
  Pod --> PVC : "utilise (claims)"
}

note right of PVC
  Le développeur n'a pas besoin de
  savoir d'où vient le stockage.
  Il exprime juste un besoin.
end note
@enduml
```

---

## 9.3. StorageClasses : Le Provisionnement Magique

### Le Problème : L'admin ne peut pas tout prévoir !

Le modèle PV/PVC est super, mais il suppose que l'administrateur a déjà créé manuellement tous les PVs dont les
développeurs pourraient avoir besoin. C'est fastidieux et peu flexible.

**Ne pourrait-on pas avoir un système où, quand un développeur fait une demande (PVC), le morceau de stockage (PV) est
créé automatiquement à la volée ?**

C'est exactement le rôle de la **StorageClass**. L'analogie est celle du **portail de commande de matériel**.
L'administrateur ne stocke pas des centaines d'ordinateurs portables d'avance. Il définit des "modèles" dans le
portail : "Modèle Développeur" (rapide, 16Go RAM), "Modèle Commercial" (léger, longue batterie)... Quand un employé
commande un "Modèle Développeur", le système passe automatiquement la commande au fournisseur et l'ordinateur est livré.

Une StorageClass est une "recette" pour créer du stockage. Elle définit :

* Le **fournisseur** de stockage (`provisioner`), ex: `ebs.csi.aws.com` pour AWS, `kubernetes.io/gce-pd` pour Google
  Cloud. Pour le développement local, Minikube et Docker Desktop en fournissent une par défaut nommée `standard` ou
  `hostpath`.
* Des **paramètres** spécifiques au fournisseur (type de disque, etc.).

Quand un PVC est créé et qu'il mentionne une StorageClass, le provisionneur de cette StorageClass crée automatiquement
un PV correspondant. C'est le **provisionnement dynamique**.

---

## 9.4. StatefulSets : Le Deployment pour les "Animaux de Compagnie"

### Le Problème : L'identité est importante

Un Deployment traite les Pods comme des entités anonymes et interchangeables. `webapp-7b8...`, `webapp-c4d...`. Pour une
base de données en cluster, c'est un problème. Les nœuds d'un cluster de base de données ont besoin d'une identité
stable et prévisible pour communiquer entre eux. Le nœud maître doit savoir qu'il peut toujours joindre ses répliques
aux adresses `db-1`, `db-2`, etc.

**Comment déployer des applications stateful qui nécessitent une identité réseau stable et un stockage persistant unique
par réplique ?**

La réponse est le **StatefulSet**. C'est un contrôleur similaire au Deployment, mais qui offre des garanties spécifiques
pour les applications stateful :

1. **Identité Réseau Stable et Unique :** Les Pods créés par un StatefulSet ont un nom prévisible et ordonné : `nom-0`,
   `nom-1`, `nom-2`... Ces noms ne changent jamais, même si le Pod est recréé.
2. **Stockage Persistant Stable et Unique :** Chaque Pod obtient son **propre PVC** à partir d'un modèle. Le Pod `db-0`
   est lié au PVC `data-db-0`, le Pod `db-1` au PVC `data-db-1`, etc. Si le Pod `db-0` est recréé, il sera reconnecté au
   même PVC `data-db-0`.
3. **Déploiement et Mise à l'échelle Ordonnés :** Les Pods sont créés, mis à jour et supprimés dans un ordre strict (0,
   puis 1, puis 2...). C'est crucial pour les systèmes en cluster.

## TP de Fin de Module : Déployer une Base de Données PostgreSQL

Déployons une base de données PostgreSQL simple mais robuste, en utilisant un StatefulSet et un stockage persistant.

**Votre mission :**

1. **Étape 1 : Le Stockage**
    * Créez un manifeste pour un **PersistentVolumeClaim (PVC)**.
    * Nommez-le `postgres-pvc`.
    * Demandez `1Gi` de stockage.
    * Laissez Kubernetes utiliser la StorageClass par défaut disponible dans votre cluster local.

2. **Étape 2 : Le Déploiement Stateful**
    * Créez un manifeste pour un **StatefulSet** nommé `postgres-ss`.
    * Il doit avoir `1` réplique.
    * Il doit gérer des Pods avec le label `app: postgres`.
    * Le conteneur utilisera l'image `postgres:13`.
    * Vous devrez fournir le mot de passe via un Secret (créez-en un ou utilisez une variable d'environnement simple
      pour ce TP, comme `POSTGRES_PASSWORD=mysecretpassword`).
    * Le conteneur doit monter le volume persistant dans le répertoire où PostgreSQL stocke ses données :
      `/var/lib/postgresql/data`. Utilisez le PVC créé à l'étape 1.

3. **Étape 3 : L'Exposition**
    * Créez un Service **`ClusterIP`** nommé `postgres-svc` pour permettre aux autres applications de se connecter à la
      base de données. Il doit cibler les Pods `app: postgres`.

4. **Étape 4 (Bonus) : Test de persistance**
    * Connectez-vous au Pod, créez une table et insérez des données.
    * Supprimez le Pod (`kubectl delete pod postgres-ss-0`).
    * Attendez que le StatefulSet le recrée.
    * Reconnectez-vous et vérifiez que vos données sont toujours là.

### Correction TP de Fin deModule {collapsible="true"}

<procedure title="Création des manifestes et application">

**Fichier `postgres-deployment.yml` (contient toutes les ressources)**

```yaml
# --- Etape 3: Le Service ---
apiVersion: v1
kind: Service
metadata:
  name: postgres-svc
spec:
  type: ClusterIP
  ports:
    - port: 5432
  selector:
    app: postgres
---
# --- Etape 1: La demande de volume (PVC) ---
# NOTE: Dans un vrai StatefulSet, le PVC serait un 'volumeClaimTemplates'.
# Pour cet exemple simplifié, nous le créons séparément.
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce # Le volume peut être monté en lecture/écriture par un seul noeud
  resources:
    requests:
      storage: 1Gi
  # storageClassName: standard # On laisse K8s choisir la classe par défaut
---
# --- Etape 2: Le StatefulSet ---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-ss
spec:
  serviceName: "postgres-svc" # Lié au service pour le DNS
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:13
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: "mysecretpassword"
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc # On utilise le PVC créé plus haut
```

*Note sur `volumeClaimTemplates` : la méthode "correcte" pour un StatefulSet serait de définir le PVC dans
un `volumeClaimTemplates` directement dans la spec du StatefulSet. Cela permet de créer un PVC par réplique. Pour notre
cas avec 1 seule réplique, cette méthode est plus simple à comprendre.*

**Application et test**

```bash
kubectl apply -f postgres-deployment.yml

# Attendre que tout soit prêt
kubectl get statefulset
kubectl get pvc
kubectl get pods

# --- Etape 4: Test de persistance ---
# Se connecter au Pod
kubectl exec -it postgres-ss-0 -- bash

# Dans le Pod, se connecter à psql
# psql -U postgres
# \l (lister les BDD)
# CREATE TABLE test (id INT);
# INSERT INTO test (id) VALUES (1);
# \q pour quitter psql
# exit pour quitter le Pod

# Supprimer le Pod
kubectl delete pod postgres-ss-0

# Attendre que le Pod soit recréé (le nom sera le même)
kubectl get pods

# Se reconnecter
kubectl exec -it postgres-ss-0 -- bash
# psql -U postgres
# SELECT * FROM test; -> Doit retourner la ligne avec id=1
# \q et exit
```

</procedure>

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quel est le rôle d'un PersistentVolumeClaim (PVC) ?**
   a) Il représente un morceau de stockage physique disponible dans le cluster.
   b) Il est une demande de stockage faite par un utilisateur ou une application.
   c) C'est un type de contrôleur pour les applications stateful.
   d) C'est un driver de stockage.

2. **Quelle est la principale différence entre un Deployment et un StatefulSet ?**
   a) Un Deployment ne peut pas utiliser de volumes persistants.
   b) Un StatefulSet fournit une identité réseau et de stockage stable et unique à chaque Pod.
   c) Un Deployment ne peut avoir qu'une seule réplique.
   d) Un StatefulSet ne peut pas être mis à jour.

3. **Qu'est-ce que le "provisionnement dynamique" du stockage ?**
   a) Le processus de création manuelle de PersistentVolumes par un administrateur.
   b) La capacité d'un Pod à changer la taille de son volume à la volée.
   c) La création automatique d'un PersistentVolume par une StorageClass en réponse à un PersistentVolumeClaim.
   d) Le montage d'un volume sur un nœud hôte.

**Questions Ouvertes :**

4. Expliquez la relation entre un PV, un PVC et une StorageClass dans le contexte du provisionnement dynamique.
5. Pourquoi la garantie de déploiement et de suppression "ordonnée" (Pod 0, puis 1, puis 2...) d'un StatefulSet est-elle
   importante pour de nombreuses applications distribuées comme les bases de données en cluster ?

---

## Conclusion

Vous avez abordé l'un des aspects les plus puissants et les plus complexes de Kubernetes : la gestion des données
persistantes. Vous comprenez maintenant le modèle d'abstraction élégant des **PV/PVC** qui sépare les préoccupations de
l'infrastructure de celles des applications. Vous savez comment le **provisionnement dynamique** via les *
*StorageClasses** automatise et simplifie la gestion du stockage.

Plus important encore, vous avez découvert le **StatefulSet**, l'outil essentiel pour exécuter des applications stateful
qui nécessitent une identité et des données stables. Vous êtes maintenant capable de déployer non seulement la partie "
calcul" de vos applications, mais aussi leur "mémoire".

Nous avons presque terminé notre tour d'horizon. Dans le dernier module, nous prendrons un peu de hauteur pour aborder
des sujets avancés comme l'exposition au trafic externe de manière plus professionnelle avec les Ingress,
l'observabilité et l'immense écosystème qui fait de Kubernetes bien plus qu'un simple orchestrateur.

### Suggestions de Projets pour Pratiquer

* **Débutant : Explorer les StorageClasses**
    * **Description :** Listez les StorageClasses disponibles dans votre cluster local et inspectez-les.
    * **Piste Technique :** Utilisez la commande `kubectl get storageclass` (ou `sc`). Puis, pour chaque classe,
      utilisez `kubectl describe storageclass <nom_de_la_classe>` pour voir quel `provisioner` elle utilise et quels
      sont ses paramètres par défaut.

* **Intermédiaire : Déployer un WordPress stateful**
    * **Description :** Déployez une application WordPress complète sur Kubernetes. WordPress a besoin d'une base de
      données (stateful) et d'un espace pour stocker les fichiers uploadés (stateful également).
    * **Piste Technique :** Vous aurez besoin de deux Deployments/StatefulSets. Un pour MySQL/MariaDB (un StatefulSet
      avec un PVC) et un pour WordPress (un Deployment standard, mais qui a aussi besoin d'un PVC pour le répertoire
      `/var/www/html`). Les deux services devront communiquer via des Services `ClusterIP`.

* **Avancé : Sauvegarde et Restauration d'un Volume Persistant**
    * **Description :** Simulez un scénario de sauvegarde et de restauration pour les données de votre base de données
      PostgreSQL du TP.
    * **Piste Technique :** Installez un outil open-source comme **Velero** (anciennement Heptio Ark). Velero s'intègre
      à l'API Kubernetes et à votre fournisseur de stockage (même local avec un provisionneur) pour prendre des "
      snapshots" de vos volumes persistants et des définitions de vos objets K8s. Déployez votre base, insérez des
      données, faites une sauvegarde avec Velero, détruisez votre PVC et votre StatefulSet, puis restaurez la sauvegarde
      avec Velero et vérifiez que les données sont revenues. C'est un exercice très proche des opérations en production.