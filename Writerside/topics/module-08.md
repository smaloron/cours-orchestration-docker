# Module 8 : Gestion des Configurations et des Secrets dans Kubernetes

Nous avons fait d'énormes progrès. Nos applications tournent, communiquent et sont exposées. Mais si nous regardons de
près, il y a un problème qui guette tout projet en croissance : la configuration est "en dur". Des valeurs comme l'URL
d'une base de données, un message de bienvenue, ou le niveau de log sont souvent directement dans l'image Docker. Si
nous voulons changer une de ces valeurs, nous devons reconstruire l'image, la pousser dans un registre, et redéployer.
C'est lent, inefficace et sujet aux erreurs.

Pire encore, où mettons-nous les informations sensibles ? Une clé d'API, un mot de passe de base de données, un
certificat TLS ? Les laisser dans une image Docker est une faille de sécurité béante.

Ce module s'attaque à ce problème fondamental. Nous allons apprendre à externaliser la configuration et les secrets de
nos applications en utilisant les outils natifs de Kubernetes : les **ConfigMaps** et les **Secrets**. C'est l'étape qui
transforme une application "qui fonctionne" en une application configurable, portable et sécurisée, prête pour
différents environnements (développement, staging, production).

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** l'importance de séparer la configuration et les secrets du code applicatif.
* **Créer** et **gérer** des ConfigMaps pour stocker des données de configuration non sensibles.
* **Injecter** des données de ConfigMaps dans les Pods sous forme de variables d'environnement ou de fichiers montés en
  volume.
* **Créer** et **gérer** des Secrets pour stocker des données sensibles.
* **Utiliser** les Secrets de manière sécurisée dans les Pods, en tant que variables d'environnement ou fichiers.

### Notions Abordées et Compétences du REAC

Ce module est directement lié aux bonnes pratiques de développement logiciel et de sécurité.

* **Notions :** Configuration externe, 12-Factor App, ConfigMap, Secret, Encodage Base64, Variable d'environnement,
  Volume.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP2 - Concevoir et développer la persistance des données :** Gérer les identifiants de connexion à une base de
      données de manière sécurisée, sans les stocker en clair.
    * **CCP4 - Participer à la gestion du cycle de vie d'une application :** Créer des applications portables dont le
      comportement peut être modifié en fonction de l'environnement (dev, prod) sans avoir à reconstruire l'image.
    * **Transverse - Sécurité :** Appliquer les principes de base de la gestion des secrets dans une infrastructure
      conteneurisée.

---

## 8.1. ConfigMaps : La Boîte à Outils de Configuration

### L'Histoire : La recette de cuisine modulable

Imaginez que votre application est un plat que vous cuisinez. L'image Docker, c'est la recette de base. Mais cette
recette, vous voulez pouvoir l'adapter facilement. Un jour, vous la voulez peu épicée (environnement de dev), un autre
jour, très relevée (environnement de prod). Vous voulez aussi pouvoir changer le type de sel utilisé sans réécrire toute
la recette.

Les **ConfigMaps** sont vos **pots à épices et vos fiches d'ingrédients optionnels**. Ce sont des objets Kubernetes
conçus pour stocker des données de configuration non sensibles sous forme de paires clé-valeur. Vous pouvez y mettre des
chaînes de caractères simples, des fichiers de configuration entiers (`nginx.conf`, `application.properties`), etc.

Ensuite, au moment de cuisiner (de lancer le Pod), vous dites à Kubernetes : "Prends la recette de base, et pour les
épices, utilise le contenu de ce pot `ConfigMap`".

### La Théorie : Créer et utiliser une ConfigMap

Une ConfigMap est un objet simple qui contient une section `data` avec des paires clé-valeur.

**Exemple de manifeste `ConfigMap` :**
`app-config.yml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # Clé-valeur simple
  LOG_LEVEL: "info"
  # Clé-valeur multiligne (pour un fichier de config)
  CUSTOM_MESSAGE: |
    Hello,
    Welcome to our application!
```

On peut la créer à partir de ce fichier (`kubectl apply -f app-config.yml`) ou directement en ligne de commande, par
exemple à partir d'un fichier existant :
`kubectl create configmap my-nginx-config --from-file=nginx.conf`

---

## 8.2. Injection de ConfigMaps : Fournir les Outils au Conteneur

Une fois la ConfigMap créée dans le cluster, elle est disponible, mais nos Pods ne la voient pas encore. Il faut la "
connecter" ou l'**injecter** dans les conteneurs qui en ont besoin. Il y a deux manières principales de le faire :

### A. En tant que Variables d'Environnement

C'est la méthode la plus simple pour des valeurs de configuration simples. Dans la définition du conteneur (dans le
manifeste du Pod/Deployment), on peut mapper des clés de la ConfigMap à des variables d'environnement.

**Exemple d'injection en variable d'environnement :**

```yaml
# ... spec.template.spec ...
containers:
  - name: my-app
    image: my-image
    env:
      # Injecte la valeur de la clé 'LOG_LEVEL' de la ConfigMap 'app-config'
      # dans la variable d'environnement 'APP_LOG_LEVEL'.
      - name: APP_LOG_LEVEL
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: LOG_LEVEL
```

### B. En tant que Fichiers dans un Volume

C'est la méthode idéale pour des fichiers de configuration entiers. Kubernetes va créer un volume spécial en mémoire et
y "matérialiser" les clés de la ConfigMap sous forme de fichiers.

**Exemple d'injection en volume :**

```yaml
# ... spec.template.spec ...
containers:
  - name: my-app
    image: my-image
    volumeMounts:
      # On monte le volume dans le conteneur
      - name: config-volume
        mountPath: /etc/config
volumes:
  # On définit le volume, en le liant à notre ConfigMap
  - name: config-volume
    configMap:
      name: app-config
```

Dans ce cas, le conteneur verra un répertoire `/etc/config` contenant deux fichiers : `LOG_LEVEL` (avec le contenu "
info") et `CUSTOM_MESSAGE` (avec le contenu multiligne).

### Exercice 1 : Configurer un message de bienvenue Nginx

1. Créez une ConfigMap nommée `nginx-homepage-config`.
2. Elle doit avoir une clé nommée `index.html` dont la valeur est un document HTML simple de votre choix (ex:
   `<h1>Page configurée via ConfigMap !</h1>`).
3. Créez un Deployment Nginx.
4. Configurez ce Deployment pour qu'il monte la ConfigMap en tant que volume, en remplaçant le fichier
   `/usr/share/nginx/html/index.html` par défaut.
5. Exposez votre Deployment avec un service `NodePort` et vérifiez dans votre navigateur que votre page personnalisée
   s'affiche.

#### Correction exercice 1 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créer la ConfigMap :** On peut le faire avec un manifeste ou plus simplement en ligne de commande.
   ```bash
   # Créer le fichier localement
   echo '<h1>Page configurée via ConfigMap !</h1>' > my-index.html

   # Créer la ConfigMap à partir du fichier
   kubectl create configmap nginx-homepage-config --from-file=index.html=my-index.html
   ```
   Vérifiez avec `kubectl get configmap nginx-homepage-config -o yaml`.

2. **Créer le manifeste `nginx-configured-deployment.yml` :**
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: nginx-configured
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: nginx-configured
     template:
       metadata:
         labels:
           app: nginx-configured
       spec:
         containers:
         - name: nginx
           image: nginx
           ports:
           - containerPort: 80
           volumeMounts:
           - name: homepage-volume
             mountPath: /usr/share/nginx/html/index.html
             subPath: index.html # Important: pour monter un seul fichier
         volumes:
         - name: homepage-volume
           configMap:
             name: nginx-homepage-config
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: nginx-configured-svc
   spec:
     type: NodePort
     selector:
       app: nginx-configured
     ports:
     - port: 80
       targetPort: 80
   ```

3. **Appliquer et vérifier :**
   ```bash
   kubectl apply -f nginx-configured-deployment.yml
   minikube service nginx-configured-svc
   # ou kubectl get svc nginx-configured-svc pour trouver le NodePort
   ```
   Votre navigateur devrait afficher la page personnalisée.

</procedure>

---

## 8.3. Secrets : Le Coffre-fort de Données Sensibles

### L'Histoire : La combinaison du coffre

Les ConfigMaps sont géniales pour les données publiques. Mais pour un mot de passe, une clé privée, un token d'API ? Les
mettre dans une ConfigMap, c'est comme écrire la combinaison d'un coffre sur un post-it collé dessus. C'est visible par
toute personne qui a un accès, même en lecture seule, au cluster.

Les **Secrets** sont les cousins sécurisés des ConfigMaps. Ils sont conçus spécifiquement pour les données sensibles.

### La Théorie : Qu'est-ce qui rend un Secret... secret ?

Un Secret fonctionne de manière très similaire à une ConfigMap, mais avec des différences clés :

* **Stockage :** Sur `etcd`, les valeurs d'un Secret sont stockées encodées en **Base64**.
  
<warning>

  **Important :** Base64 n'est **PAS** du chiffrement. C'est un encodage qui empêche de lire le secret par-dessus l'épaule, mais il est trivial à décoder. La vraie sécurité vient du contrôle d'accès (RBAC) de Kubernetes et du chiffrement au repos de `etcd` (qui doit être activé par l'administrateur du cluster).

</warning>
  
* **Accès :** Kubernetes limite l'accès aux Secrets. Un Pod ne peut accéder qu'aux Secrets explicitement montés pour
  lui.
* **Utilisation :** On les injecte exactement de la même manière que les ConfigMaps (variables d'environnement ou
  volumes).

Pour créer un secret, on doit fournir des valeurs encodées en Base64.
`echo -n 'mon_mot_de_passe' | base64`

## 8.4. Utilisation des Secrets dans les Pods

La syntaxe pour utiliser un Secret dans un Pod est presque identique à celle d'une ConfigMap. On remplace simplement
`configMapKeyRef` par `secretKeyRef` ou `configMap` (pour les volumes) par `secret`.

**Exemple d'injection d'un Secret en variable d'environnement :**

```yaml
# ...
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials # Le nom du Secret
        key: password       # La clé dans le Secret
```

<warning>

**Bonne pratique de sécurité :** Il est souvent préférable de monter les secrets en tant que **fichiers dans un volume** plutôt qu'en variables d'environnement. Les variables d'environnement peuvent être plus facilement exposées (par des logs, des crash dumps, ou l'interface de débogage du cluster).

</warning>

---

## TP de Fin de Module : Déployer une Application avec Configuration et Secrets

Déployons une application "factice" qui a besoin d'une configuration et d'un mot de passe pour démarrer.

**Votre mission :**

1. **Étape 1 : Créer les ressources**
    * Créez une **ConfigMap** nommée `my-app-config` avec les clés :
        * `APP_COLOR: "blue"`
        * `APP_MODE: "production"`
    * Créez un **Secret** nommé `my-app-secret` avec la clé :
        * `API_TOKEN` et la valeur `azerty12345` (n'oubliez pas de l'encoder en Base64).

2. **Étape 2 : Le Déploiement**
    * Créez un manifeste de Deployment nommé `my-app-deploy`.
    * L'image à utiliser est `alpine`. Le conteneur doit exécuter une commande qui affiche les variables d'environnement
      et le contenu d'un fichier secret, puis se met en veille. La commande sera :
      `sh -c "echo 'Configuration:'; printenv | grep APP; echo 'Secrets:'; cat /etc/secrets/token; sleep 3600"`
    * Injectez les valeurs de la **ConfigMap** en tant que **variables d'environnement** (`APP_COLOR` et `APP_MODE`).
    * Injectez la valeur du **Secret** en tant que **fichier** dans un volume monté à l'emplacement
      `/etc/secrets/token`.

3. **Étape 3 : Vérification**
    * Déployez l'application.
    * Consultez les logs du Pod pour vérifier que la configuration et le secret ont bien été injectés et sont visibles
      par l'application.

### Correction TP de Fin de Module {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Étape 1 : Création de la ConfigMap et du Secret**
   ```bash
   # Créer la ConfigMap
   kubectl create configmap my-app-config \
     --from-literal=APP_COLOR=blue \
     --from-literal=APP_MODE=production

   # Créer le Secret
   kubectl create secret generic my-app-secret \
     --from-literal=API_TOKEN=azerty12345
   
   # Pour vérifier, la valeur est automatiquement encodée en base64:
   # kubectl get secret my-app-secret -o yaml
   ```

2. **Étape 2 : Créer le manifeste `my-app-deployment.yml`**
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: my-app-deploy
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: my-app
     template:
       metadata:
         labels:
           app: my-app
       spec:
         containers:
         - name: app-container
           image: alpine
           command: ["sh", "-c"]
           args:
           - |
             echo "Configuration:"
             printenv | grep APP
             echo "Secret:"
             cat /etc/secrets/api-token
             echo "---"
             sleep 3600
           env:
             - name: APP_COLOR
               valueFrom:
                 configMapKeyRef:
                   name: my-app-config
                   key: APP_COLOR
             - name: APP_MODE
               valueFrom:
                 configMapKeyRef:
                   name: my-app-config
                   key: APP_MODE
           volumeMounts:
           - name: secret-volume
             mountPath: "/etc/secrets"
             readOnly: true
         volumes:
         - name: secret-volume
           secret:
             secretName: my-app-secret
             items: # On mappe la clé 'API_TOKEN' au fichier 'api-token'
             - key: API_TOKEN
               path: api-token
   ```

3. **Étape 3 : Déployer et vérifier les logs**
   ```bash
   kubectl apply -f my-app-deployment.yml

   # Attendre que le Pod soit Running
   kubectl get pods

   # Récupérer le nom du Pod
   POD_NAME=$(kubectl get pods -l app=my-app -o jsonpath='{.items[0].metadata.name}')

   # Afficher les logs
   kubectl logs $POD_NAME
   ```
   La sortie attendue dans les logs est :
   ```
   Configuration:
   APP_COLOR=blue
   APP_MODE=production
   Secret:
   azerty12345
   ---
   ```

</procedure>

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quelle est la principale raison d'utiliser une ConfigMap ?**
   a) Pour stocker les mots de passe de l'application.
   b) Pour découpler les données de configuration de l'image du conteneur, permettant des modifications sans
   reconstruction.
   c) Pour accélérer le temps de démarrage des Pods.
   d) Pour définir les règles réseau d'un Pod.

2. **Lors de la création d'un Secret Kubernetes, les données que vous fournissez sont :**
   a) Chiffrées avec un algorithme fort comme AES-256.
   b) Stockées en clair.
   c) Encodées en Base64.
   d) Hachées avec SHA-256.

3. **Vous avez une configuration composée de 5 fichiers différents que votre application doit lire. Quelle est la
   meilleure façon de les fournir à votre Pod ?**
   a) Créer 5 ConfigMaps différentes et les injecter en 5 variables d'environnement.
   b) Créer une seule ConfigMap avec 5 clés (une pour chaque fichier) et la monter en tant que volume.
   c) Reconstruire l'image Docker avec les 5 fichiers de configuration.
   d) Les stocker dans un Secret.

**Questions Ouvertes :**

4. Expliquez pourquoi monter un secret en tant que fichier est généralement considéré comme plus sûr que de l'injecter
   en tant que variable d'environnement.
5. Vous mettez à jour une ConfigMap. Que devez-vous faire pour que les Pods d'un Deployment existant utilisent la
   nouvelle version de la configuration ?

---

## Conclusion

Vous avez ajouté une compétence cruciale à votre arsenal : la gestion de la configuration externe. Vous savez maintenant
faire la distinction claire entre le code (dans l'image), la configuration non sensible (dans les **ConfigMaps**) et les
données critiques (dans les **Secrets**). Vous maîtrisez les deux techniques d'injection - variables d'environnement et
volumes - et savez quand utiliser l'une ou l'autre.

Vos applications sont maintenant plus propres, plus sûres et beaucoup plus flexibles. Mais il reste un domaine que nous
avons à peine effleuré : les données qui doivent survivre à un redémarrage de Pod. Comment gérer une base de données,
dont les fichiers doivent être persistants ? Comment Kubernetes gère-t-il le stockage ? C'est le sujet passionnant du
prochain module, où nous plongerons dans les **Volumes**, les **PersistentVolumes** et les **PersistentVolumeClaims**.

### Suggestions de Projets pour Pratiquer

* **Débutant : Injecter toutes les clés d'une ConfigMap**
    * **Description :** Créez une ConfigMap avec 3 ou 4 clés. Injectez-les toutes en tant que variables d'environnement
      dans un Pod sans avoir à déclarer chaque clé une par une.
    * **Piste Technique :** Dans la `spec` du conteneur, au lieu d'utiliser `env`, utilisez `envFrom`. Cette clé vous
      permet de référencer une ConfigMap (avec `configMapRef`) ou un Secret. Toutes les clés de l'objet référencé
      deviendront des variables d'environnement dans le conteneur.

* **Intermédiaire : Mettre à jour une configuration et voir le changement**
    * **Description :** Reprenez l'exercice 1 (Nginx avec la page personnalisée). Mettez à jour la ConfigMap avec un
      nouveau contenu HTML, puis faites en sorte que le Pod Nginx affiche la nouvelle page sans le redéployer
      manuellement.
    * **Piste Technique :** Par défaut, les volumes ConfigMap sont mis à jour dynamiquement. Cependant, Nginx ne relit
      pas le fichier `index.html` une fois chargé. La solution est de déclencher un "rollout" du déploiement. Une
      technique courante est d'ajouter une `annotation` dans le template du Pod (ex: `config-hash: <valeur>`). Quand
      vous mettez à jour la ConfigMap, vous changez aussi la valeur de cette annotation dans le manifeste du Deployment.
      En réappliquant le manifeste, Kubernetes verra que le template du Pod a changé et déclenchera un rolling update.

* **Avancé : Gérer des certificats TLS avec des Secrets**
    * **Description :** Créez un Secret de type `kubernetes.io/tls`. Ce type de secret est spécialement conçu pour
      stocker une clé privée et un certificat. Montez ce secret dans un Pod Nginx et configurez Nginx pour servir du
      trafic en HTTPS.
    * **Piste Technique :** Vous devrez d'abord générer un certificat auto-signé et une clé privée avec `openssl`.
      Ensuite, utilisez `kubectl create secret tls my-tls-secret --cert=path/to/cert.pem --key=path/to/key.pem`. Montez
      ce secret en tant que volume. Vous aurez aussi besoin d'une ConfigMap pour le `nginx.conf` qui contiendra la
      configuration du bloc `server` pour écouter sur le port 443 et utiliser les fichiers de certificat et de clé
      montés. C'est un exercice très complet.