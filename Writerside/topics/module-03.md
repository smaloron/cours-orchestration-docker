# Module 3 : Déploiement et Gestion avec Docker Swarm

Dans le module précédent, nous avons assemblé notre usine. Nous avons connecté les machines, établi la hiérarchie entre
les managers (les contremaîtres) et les workers (les ouvriers). Pour l'instant, notre usine est impeccable, mais
silencieuse. Les machines sont allumées, mais elles n'ont reçu aucune instruction.

Ce module est celui où nous passons de l'architecte à l'ingénieur de production. Nous allons apprendre à donner des
ordres à notre cluster : comment démarrer une production, comment accélérer la cadence lorsque la demande explose, et
comment changer de modèle de production sans jamais arrêter les machines. Vous allez devenir le véritable pilote de
votre infrastructure Swarm.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Déployer** une application conteneurisée en tant que service sur un cluster Swarm.
* **Mettre à l'échelle** (scaler) un service pour répondre aux variations de charge.
* **Mettre à jour** un service en utilisant une stratégie de "rolling update" pour garantir une absence d'interruption.
* **Effectuer un rollback** vers une version précédente en cas de problème.
* **Déployer** une application multi-services complète en utilisant une stack Swarm.

### Notions Abordées et Compétences du REAC

Ce module est au cœur du déploiement d'applications modernes et distribuées.

* **Notions :** Service Swarm, Tâche, Réplique, Scalabilité horizontale, Déploiement continu (Rolling Update), Rollback,
  Stack Swarm, Fichier Compose v3.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Déployer, configurer et mettre à jour
      les différentes couches d'une application dans un environnement de production simulé.
    * **CCP4 - Participer à la gestion du cycle de vie d'une application :** Mettre en œuvre des stratégies de
      déploiement et de mise à jour qui minimisent l'impact sur les utilisateurs.

---

## 3.1. Déploiement de Services : Donner le premier ordre

### Le Problème : Une usine vide ne sert à rien

Notre cluster est prêt, mais il ne fait rien. Comment lui dire : "Je veux que tu fasses tourner un serveur web Nginx, et
je veux qu'il soit accessible depuis l'extérieur" ?

Avec un simple conteneur, nous utilisions `docker run`. C'était un ordre direct et impératif : "Exécute ceci,
maintenant". Mais dans un cluster, nous ne voulons pas dire "Exécute ce conteneur sur la machine X". Nous voulons dire
au manager : "Mon **objectif** est d'avoir un serveur web qui tourne. Débrouille-toi pour que ce soit le cas, et
assure-toi qu'il reste en vie". C'est une approche **déclarative**.

L'analogie est celle du **thermostat**. Vous ne dites pas à votre chaudière "Allume-toi pendant 5 minutes". Vous lui
donnez un objectif : "Je veux que la température soit de 20°C". Le thermostat (l'orchestrateur) compare en permanence la
température actuelle (l'état réel) à votre objectif (l'état désiré) et allume ou éteint la chaudière pour maintenir cet
état. C'est la **boucle de réconciliation**.

### La Théorie : De `docker run` à `docker service create`

Dans Swarm, l'unité de déploiement est le **service**. La commande `docker service create` est l'équivalent déclaratif
de `docker run`.

| `docker run` (Impératif)                          | `docker service create` (Déclaratif)                                                                         |
|:--------------------------------------------------|:-------------------------------------------------------------------------------------------------------------|
| "Démarre **un conteneur** sur **cette machine**." | "Assure-toi qu'il y ait **N conteneurs (tâches)** de ce type qui tournent **quelque part dans le cluster**." |
| Si le conteneur s'arrête, il reste arrêté.        | Si une tâche s'arrête, le manager la redémarre ailleurs pour maintenir l'état désiré.                        |

La commande `docker service create` prend des options très similaires à `docker run`, comme `--name`, `-p` (qui devient
`--publish`), etc.

```plantuml
@startuml
!theme plain

actor User

box "Cluster Swarm"
  participant "Manager" as Mgr
  participant "Worker 1" as W1
  participant "Worker 2" as W2
end box

User -> Mgr : docker service create --replicas 2 --name my-web nginx
activate Mgr

Mgr -> Mgr : Crée le "Service"\n(état désiré : 2 répliques)
Mgr -> W1 : Planifie Tâche 1
activate W1
W1 -> W1 : Démarre le conteneur Nginx
W1 --> Mgr : État : Tâche 1 OK
deactivate W1

Mgr -> W2 : Planifie Tâche 2
activate W2
W2 -> W2 : Démarre le conteneur Nginx
W2 --> Mgr : État : Tâche 2 OK
deactivate W2

deactivate Mgr
@enduml
```

### Exemple Concret : Déployer un service Nginx

<procedure title="Lancement de notre premier service">

1. **Assurez-vous d'être sur un nœud manager de votre cluster.**

2. **Créez le service :**
   ```bash
   docker service create \
     --name web-server \
     --replicas 2 \
     --publish published=8080,target=80 \
     nginx:latest
   ```
    * `--name web-server` : On nomme notre service.
    * `--replicas 2` : On demande à Swarm de maintenir 2 instances de ce conteneur.
    * `--publish ...` : On expose le port 80 du service sur le port 8080 de **tous les nœuds du cluster**. C'est le *
      *Routing Mesh**.

<note title="Avec DinD, il faut exécuter la commande sur le noeud manager">

```bash
docker exec manager \
  docker service create \
  --name web-server \
  --replicas 2 \
  --publish published=8080,target=80 \
  nginx:latest
```

</note>

3. **Inspectez votre service :**
   ```bash
   # Voir la liste des services
   docker service ls

   # Voir les tâches (conteneurs) de notre service
   docker service ps web-server
   ```
   Vous verrez que Swarm a réparti les deux tâches sur vos différents nœuds.

4. **Ajoutez la ligne suivante** sur le service manager de docker-compose-swarm.yml pour exposer le port 8080. Ceci
   n'est nécéssaire que si vous utilisez `DinD` car le port exposé sur le docker dun conteneur manager doit aussi
   l'être sur celui de la machine hôte.

```yaml
ports:
  - "8080:8080"
```

5.**Testez l'accès :** Ouvrez votre navigateur et allez sur `http://<IP_DE_NIMPORTE_QUEL_NOEUD>:8080`. Même si vous
accédez à un worker qui ne fait pas tourner le conteneur, le Routing Mesh redirigera votre requête vers un nœud qui
l'héberge. C'est magique !

<note>

Avec `DinD`, il faut replacer l'IP du noeud pas `localhost`

</note>

</procedure>

---

## 3.2. Gestion des Répliques et Scalabilité : S'adapter à la demande

### Le Problème : Le pic de trafic de 20h !

Votre service `web-server` tourne avec 2 répliques. Mais à 20h, tout le monde se connecte. Votre site devient lent. Vous
avez besoin de plus de puissance, et vite !

**Comment augmenter la capacité de mon service pour gérer une charge plus importante, sans aucune interruption ?**

C'est comme ouvrir de **nouvelles caisses** dans un supermarché quand les files d'attente s'allongent. Vous ne fermez
pas le magasin pour le faire. Vous ouvrez simplement une caisse, puis une autre, et le flux de clients se répartit
naturellement. C'est la **scalabilité horizontale**.

### La Théorie : Changer l'état désiré avec `docker service scale`

La commande la plus simple et la plus puissante de Swarm est peut-être `docker service scale`. Elle permet de modifier
le nombre de répliques d'un service existant. Vous changez simplement votre objectif sur le thermostat, et Swarm
s'occupe du reste.

La syntaxe est triviale : `docker service scale <NOM_DU_SERVICE>=<NOMBRE_DE_REPLIQUES>`

Lorsque vous augmentez le nombre de répliques :

1. Le manager détecte que l'état actuel (ex: 2 répliques) ne correspond plus à l'état désiré (ex: 5 répliques).
2. Il planifie 3 nouvelles tâches sur les workers les plus disponibles.
3. Le Routing Mesh intègre immédiatement ces nouvelles tâches dans son équilibrage de charge.

### Exercice 2 : Gérer un pic de charge

1. Assurez-vous que votre service `web-server` de l'exercice précédent est toujours en cours d'exécution avec 2
   répliques.
2. Utilisez `docker service ps web-server` pour voir où tournent les conteneurs.
3. Simulez un pic de charge en scalant le service à **5 répliques**.
4. Vérifiez à nouveau avec `docker service ps` que 3 nouvelles tâches ont été créées et sont réparties sur votre
   cluster.
5. Simulez la fin du pic de charge en revenant à **3 répliques**. Observez comment Swarm arrête 2 des tâches.

#### Correction exercice 2 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Vérification initiale :**
   ```bash
   docker service ls
   # S'assurer que web-server a bien 2/2 répliques
   ```

2. **Mise à l'échelle vers le haut (scale up) :**
   ```bash
   docker service scale web-server=5
   ```

3. **Vérification de la mise à l'échelle :**
   ```bash
   # Attendre quelques secondes...
   docker service ps web-server
   ```
   La sortie devrait maintenant lister 5 tâches avec le statut `Running`. Vous pouvez voir sur quels nœuds elles ont été
   déployées.

4. **Mise à l'échelle vers le bas (scale down) :**
   ```bash
   docker service scale web-server=3
   ```

5. **Vérification finale :**
   ```bash
   docker service ps web-server
   ```
   Vous verrez maintenant 3 tâches `Running` et 2 tâches plus anciennes avec le statut `Shutdown`. Swarm a
   intelligemment arrêté les instances excédentaires.

</procedure>

---

## 3.3. Mise à Jour et Rollback de Services : Évoluer sans tout casser

### Le Problème : Déployer la V2 sans effrayer les utilisateurs

Votre équipe a développé une nouvelle version de l'application. La nouvelle image Docker `nginx:1.21-alpine` est prête.
Comment la déployer pour remplacer l'ancienne version, sans que les utilisateurs ne voient une page d'erreur, même
pendant une seconde ? Et si la V2 contient un bug majeur, comment revenir en arrière rapidement ?

C'est l'équivalent de **changer les moteurs d'un avion en plein vol**. Vous ne pouvez pas arrêter tous les moteurs en
même temps. Vous devez les remplacer un par un, en vous assurant que l'avion continue de voler à chaque étape. C'est une
**mise à jour progressive** ou "rolling update".

### La Théorie : `docker service update` et la magie du déploiement continu

La commande `docker service update` permet de modifier n'importe quel paramètre d'un service existant, y compris le plus
important : son image.

Par défaut, Swarm applique une stratégie de "rolling update" :

1. Il arrête une ancienne tâche (conteneur v1).
2. Il démarre une nouvelle tâche avec la nouvelle image (conteneur v2).
3. Il attend que la nouvelle tâche soit "saine" (en cours d'exécution).
4. Il passe à la tâche suivante, et ainsi de suite.

```plantuml
@startuml
!theme plain
title Rolling Update (parallélisme de 1)

participant "Tâche 1 (v1)" as T1
participant "Tâche 2 (v1)" as T2
participant "Tâche 3 (v1)" as T3

== Début de la mise à jour vers v2 ==
... 5 secondes ...
deactivate T1
participant "Tâche 1 (v2)" as T1_v2
T1_v2 is Running
... 5 secondes ...
deactivate T2
participant "Tâche 2 (v2)" as T2_v2
T2_v2 is Running
... 5 secondes ...
deactivate T3
participant "Tâche 3 (v2)" as T3_v2
T3_v2 is Running
== Fin de la mise à jour ==
@enduml
```

On peut contrôler ce comportement avec des options comme :

* `--update-parallelism N` : Mettre à jour N tâches à la fois.
* `--update-delay D` : Attendre D secondes entre chaque mise à jour.

Et si ça se passe mal ? `docker service rollback <NOM_DU_SERVICE>` permet d'annuler la mise à jour et de revenir
immédiatement à la configuration précédente.

### Exercice 3 : Mettre à jour et revenir en arrière

1. Créez un nouveau service avec une image spécifique d'Alpine Linux :
   ```bash
   docker service create \
     --name my-os \
     --replicas 3 \
     alpine:3.14
   ```
   (Note : ce service va démarrer et s'arrêter immédiatement, c'est normal car Alpine n'a pas de commande longue à
   exécuter. `docker service ps my-os` vous montrera les tâches qui tentent de redémarrer). Pour le rendre persistant,
   ajoutons une commande :
   ```bash
   # Supprimons le service précédent
   docker service rm my-os
   # Créons le bon service
   docker service create \
     --name my-os \
     --replicas 3 \
     alpine:3.14 sh -c "sleep 3600"
   ```
2. Mettez à jour le service pour utiliser la version `alpine:3.15`. Observez avec `docker service ps my-os` comment les
   anciennes tâches sont arrêtées et les nouvelles démarrées.
3. Simulez une mise à jour ratée en essayant de déployer une version qui n'existe pas, comme `alpine:does-not-exist`.
   Observez le résultat.
4. Effectuez un rollback pour revenir à la version qui fonctionnait (`alpine:3.15`).

#### Correction exercice 3 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Création du service initial :**
   ```bash
   docker service create \
     --name my-os --replicas 3 alpine:3.14 sh -c "sleep 3600"
   ```
   Vérifiez avec `docker service ps my-os` que vous avez 3 tâches `alpine:3.14` en cours.

2. **Mise à jour vers la version 3.15 :**
   ```bash
   docker service update --image alpine:3.15 my-os
   ```
   Si vous lancez `docker service ps my-os` plusieurs fois rapidement, vous verrez le processus de rolling update en
   action : des tâches 3.14 en `Shutdown` et des tâches 3.15 en `Running`.

3. **Simuler une mise à jour ratée :**
   ```bash
   docker service update --image alpine:does-not-exist my-os
   ```
   Après un moment, `docker service ps my-os` montrera des tâches en échec avec un message d'erreur comme "no such
   image". Le service sera dans un état "en pause" au milieu de la mise à jour.

4. **Effectuer un rollback :**
   ```bash
   docker service rollback my-os
   ```
   Swarm va immédiatement annuler la mise à jour ratée et redéployer des tâches avec la configuration précédente qui
   fonctionnait, c'est-à-dire `alpine:3.15`.
   Vérifiez avec `docker service ps my-os` : vous devriez revoir 3 tâches `alpine:3.15` en état `Running`.

</procedure>

---

## 3.4. Déploiement de Stacks avec Docker Compose : L'orchestre au complet

### Le Problème : La multiplication des commandes

Utiliser `docker service create` pour chaque service de notre application de vote (vote, result, worker, redis, db)
serait fastidieux et source d'erreurs. Nous avions résolu ce problème localement avec Docker Compose.

**Comment peut-on déployer toute notre application multi-services sur Swarm, en utilisant la simplicité d'un
fichier `docker-compose.yml` ?**

La réponse est : **on peut !** Swarm est nativement capable de comprendre les fichiers Docker Compose (version 3 et
plus). Un ensemble de services déployés ensemble à partir d'un fichier Compose s'appelle une **Stack**.

### La Théorie : `docker stack deploy` et la clé `deploy`

Pour adapter un fichier `docker-compose.yml` pour Swarm, on utilise une clé spéciale : `deploy`. Tout ce qui concerne
l'orchestration (nombre de répliques, stratégie de mise à jour, contraintes de placement) se met sous cette clé.

**Exemple d'un `docker-compose.yml` adapté pour Swarm :**

```yaml
version: "3.8"

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
# ... les réseaux sont créés en mode "overlay" par défaut
```

La commande pour déployer ceci n'est pas `docker-compose up`, mais :
`docker stack deploy -c <fichier_compose> <nom_de_la_stack>`

Swarm va alors lire ce fichier et exécuter tous les `docker service create` nécessaires pour vous.

<note>

Avec Multipass, il faut d'abord transférer le fichier à la VM

```bash
multipass transfer docker-stack.yml manager:/home/ubuntu/

multipass exec manager -- docker stack deploy -c /home/ubuntu/docker-stack.yml webapp
```

</note>

---

## Exemple : Déployer l'Application de Vote en mode Swarm

Reprenons notre application de vote du premier module.

**Votre mission :**

1. Créez un fichier `docker-compose.yml` adapté pour un déploiement sur Swarm.
2. Déployez cette application en tant que stack nommée `voteapp`.
3. Vérifiez que tous les services tournent correctement.
4. Mettez à l'échelle le service `vote` à 4 répliques.

**Cahier des charges pour le `docker-compose.yml` :**

* Utilisez les mêmes services que dans le TP du Module 1.
* Pour chaque service, ajoutez une section `deploy`.
* Le service `vote` aura **2 répliques**.
* Le service `result` aura **1 réplique**.
* Le service `worker` aura **1 réplique**.
* Les services `redis` et `db` n'auront qu'**1 réplique** (ce sont des services "stateful", la mise à l'échelle est plus
  complexe et sera vue plus tard).
* Définissez des politiques de redémarrage (`restart_policy`) en cas d'échec (`on-failure`).

### Procèdure

Voici le fichier `docker-compose.yml` que nous avons vu au début de la formation.

```yaml
services:
  # --- Redis (front-tier) ---
  redis:
    image: redis:7-alpine
    networks:
      - front-tier
    expose:
      - "6379"

  # --- Base PostgreSQL (back-tier) ---
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro # création de la table
    networks:
      - back-tier
    expose:
      - "5432"

  # --- Application Python (vote) ---
  vote:
    build: ./vote
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    ports:
      - "5100:5000"   # accessible depuis l’hôte
    depends_on:
      - redis
    networks:
      - front-tier

  # --- Application Node.js (result) ---
  result:
    build: ./result
    environment:
      PGHOST: db
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "3100:3000"   # accessible depuis l’hôte
    depends_on:
      - db
    networks:
      - back-tier

  # --- Worker .NET (traitement) ---
  worker:
    build: ./worker
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
      PGHOST: db
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      - redis
      - db
    networks:
      - front-tier   # pour lire les votes
      - back-tier    # pour écrire les résultats

# --- Réseaux ---
networks:
  front-tier:
    driver: bridge
  back-tier:
    driver: bridge

# --- Volumes ---
volumes:
  pgdata:
```

Il y a plusieurs choses à modifier dans ce fichier pour pouvoir l'utiliser dans le contexte d'un déploiement Swarm.

- build: : Le manager Swarm ne peut pas construire d'images. Il ne connaît pas le contexte de build (./vote, ./result,
  etc.) qui se trouve sur notre machine locale. Il a besoin de tirer des images déjà construites depuis un registre.
- volumes: (bind mount) : Le chemin ./db/init.sql est local à notre machine. Si le conteneur PostgreSQL est déployé
  sur worker2, ce nœud n'aura aucune idée de l'existence de ce fichier.
- networks: : Le driver: bridge crée un réseau local à une seule machine. Pour que les conteneurs communiquent entre
  les différents nœuds du cluster, il faut un réseau de type overlay.
- depends_on : Bien que les versions récentes de Compose le gèrent mieux, en Swarm, la robustesse est assurée par des
  deploy policies (restart, healthchecks) plutôt que par l'ordre de démarrage.

<procedure title="Plan d'action">

1. Créer un Registre Docker Local : Pour stocker nos images custom (vote, result, worker).
2. Construire et Pousser les Images : Nous allons construire les images sur notre machine puis les pousser sur notre
   registre local.
3. Adapter le Fichier Compose : Nous créerons un docker-stack.yml optimisé pour Swarm (sans build, avec des deploy
   policies et des réseaux overlay).
4. Gérer les Fichiers de Configuration : Nous transférerons les fichiers nécessaires (.env, init.sql) sur le nœud
   manager.
5. Déployer sur le Cluster.

</procedure>

<procedure title="Étapes du déploiement">

<step>

**Lancer un Registre Docker Local**

Sur la macine hôte, pas sur une VM

```bash
docker run -d -p 5000:5000 --name registry registry:2
```

</step>

<step>

**Préparer, Construire et Pousser les Images**

<procedure>
<step>

Trouvez l'IP de votre machine hôte sur le réseau de Multipass.
Les VMs Multipass devront contacter ce registre.
localhost ne fonctionnera pas depuis une VM.

**Sur macOS**

```bash
ipconfig getifaddr en0 (ou en1 si en Wi-Fi)
```

**Sur Linux**

```bash
ip -4 addr show $(ip route | grep default | awk '{print $5}') | grep inet | awk '{print $2}' | cut -d/ -f1
```

**Sur Windows (WSL)**

```bash
ipconfig | findstr /i "vEthernet (WSL)" -A 4 | findstr /i "IPv4"
```

Notez cette IP. Disons que c'est 192.168.1.100.
</step>

<step>

Taguez, construisez et poussez chaque image custom en remplaçant <VOTRE_IP_HOTE> par l'IP trouvée :

```bash
# Image VOTE
docker build -t <VOTRE_IP_HOTE>:5000/voteapp-vote ./vote
docker push <VOTRE_IP_HOTE>:5000/voteapp-vote

# Image RESULT
docker build -t <VOTRE_IP_HOTE>:5000/voteapp-result ./result
docker push <VOTRE_IP_HOTE>:5000/voteapp-result

# Image WORKER
docker build -t <VOTRE_IP_HOTE>:5000/voteapp-worker ./worker
docker push <VOTRE_IP_HOTE>:5000/voteapp-worker
```

</step>
</procedure>
</step>

Créez un nouveau fichier docker-stack.yml. C'est notre version adaptée pour Swarm. Notez les changements :

- build est remplacé par image avec le nom complet de l'image sur notre registre.
- Les réseaux sont de type overlay.
- Un bloc deploy est ajouté pour gérer les contraintes (par exemple, forcer la DB à tourner sur le manager pour
  trouver le fichier init.sql).

<warning>
N'oubliez pas de remplacer `VOTRE_IP_HOTE` dans ce fichier !
</warning>

```yaml
version: "3.9"

services:
  # --- Redis (front-tier) ---
  redis:
    image: redis:7-alpine
    networks:
      - front-tier

  # --- Base PostgreSQL (back-tier) ---
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - /home/ubuntu/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - back-tier
    deploy:
      placement:
        constraints: [ node.role == manager ] # Force sur le manager pour trouver init.sql

  # --- Application Python (vote) ---
  vote:
    image: <VOTRE_IP_HOTE>:5000/voteapp-vote  # <-- IMAGE DU REGISTRE
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    ports:
      - "5100:5000"
    networks:
      - front-tier

  # --- Application Node.js (result) ---
  result:
    image: <VOTRE_IP_HOTE>:5000/voteapp-result # <-- IMAGE DU REGISTRE
    environment:
      PGHOST: db
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "3100:3000"
    networks:
      - back-tier

  # --- Worker .NET (traitement) ---
  worker:
    image: <VOTRE_IP_HOTE>:5000/voteapp-worker # <-- IMAGE DU REGISTRE
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
      PGHOST: db
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
    networks:
      - front-tier
      - back-tier
    deploy:
      replicas: 2 # Exemple : on peut scaler le worker

# --- Réseaux ---
networks:
  front-tier:
    driver: overlay
  back-tier:
    driver: overlay

# --- Volumes ---
volumes:
  pgdata:
  # Le volume sera créé sur le noeud où le service db est déployé (ici le manager)
```

<step>

Préparer les Fichiers de Configuration

Créer un fichier .env pour les variables d'environnement :

```
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=voting_db
```

</step>

<step>

Déployer sur le Cluster Multipass

<procedure>
<step>
Transférez les fichiers nécessaires sur le nœud manager

```bash
# Transférer le fichier de stack
multipass transfer docker-stack.yml manager:/home/ubuntu/

# Transférer le script d'initialisation de la BDD
multipass transfer db/init.sql manager:/home/ubuntu/

# Transférer les variables d'environnement
multipass transfer .env manager:/home/ubuntu/
```

</step>

<step>

Déployez la stack !

```bash
multipass exec manager -- bash -c export $(grep -v '^#' .env | xargs) 

multipass exec manager -- docker stack deploy -c docker-stack.yml voteapp
```

- `grep -v '^#' .env | xargs` lit le fichier .env, ignore les commentaires et prépare les variables.
- `export ...` les charge dans l'environnement.
- `&& docker stack deploy ...` exécute le déploiement.

</step>
</procedure>

</step>

<step>

Vérifier et Tester

**Verifier que tous les services sont lancés**

```bash
multipass exec manager -- docker service ls
```

**Récupérer l'IP du manager**

```bash
multipass info manager
```

**Tester les applications**

- Application de vote : `http://<IP_DU_NODE>:5100`
- Application de résultats : `http://<IP_DU_NODE>:3100`

</step>

<step>

Modifier le déploiement

**Mettre à l'échelle**

```bash
multipass exec manager -- docker service scale voteapp_vote=4

# Vérification de la mise à l'échelle
multipass exec manager -- docker service ps voteapp_vote
```

**Nettoyer le déploiement**

```bash
multipass exec manager -- docker stack rm voteapp
```

</step>

</procedure>

#### Alternative au registry local

Dans un contexte de déploiement professionnel, il sera judicieux de remplacer le registry local par Docker Hub.
Pour cela, il faut bien entendu disposer d'un compte sur ce service.

<procedure>
<step>

Se connecter à un compte Docker Hub

```bash
docker login
```

</step>

<step>

Construire, Tagger et Pousser les Images vers Docker Hub

```bash

# Image VOTE
docker build -t <VOTRE_USERNAME_DOCKERHUB>/voteapp-vote:latest ./vote
docker push <VOTRE_USERNAME_DOCKERHUB>/voteapp-vote:latest

# Image RESULT
docker build -t <VOTRE_USERNAME_DOCKERHUB>/voteapp-result:latest ./result
docker push <VOTRE_USERNAME_DOCKERHUB>/voteapp-result:latest

# Image WORKER
docker build -t <VOTRE_USERNAME_DOCKERHUB>/voteapp-worker:latest ./worker
docker push <VOTRE_USERNAME_DOCKERHUB>/voteapp-worker:latest

```

</step>

<step>

Mettre à Jour le Fichier docker-stack.yml

```yaml
version: "3.9"

services:
  redis:
    image: redis:7-alpine
    networks:
      - front-tier

  db:
    image: postgres:16-alpine
    # ... (le reste de la config de la DB ne change pas)
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - /home/ubuntu/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - back-tier
    deploy:
      placement:
        constraints: [ node.role == manager ]

  vote:
    # --- CHANGEMENT ICI ---
    image: <VOTRE_USERNAME_DOCKERHUB>/voteapp-vote:latest
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    ports:
      - "5100:5000"
    networks:
      - front-tier

  result:
    # --- CHANGEMENT ICI ---
    image: <VOTRE_USERNAME_DOCKERHUB>/voteapp-result:latest
    environment:
      PGHOST: db
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "3100:3000"
    networks:
      - back-tier

  worker:
    # --- CHANGEMENT ICI ---
    image: <VOTRE_USERNAME_DOCKERHUB>/voteapp-worker:latest
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
      PGHOST: db
      PGPORT: "5432"
      PGDATABASE: ${POSTGRES_DB}
      PGUSER: ${POSTGRES_USER}
      PGPASSWORD: ${POSTGRES_PASSWORD}
    networks:
      - front-tier
      - back-tier
    deploy:
      replicas: 2

# Les réseaux et volumes ne changent pas
networks:
  front-tier:
    driver: overlay
  back-tier:
    driver: overlay
volumes:
  pgdata:
```

</step>

</procedure>

##### Important : Images Publiques vs Privées
Par défaut, les images que vous poussez sur Docker Hub sont publiques. N'importe qui peut les télécharger. Pour ce
projet de formation, c'est parfait et ne demande aucune configuration supplémentaire.

Si vos images étaient privées, il faudrait que votre cluster Swarm s'authentifie auprès de Docker Hub. Pour cela, vous
utiliseriez l'option `--with-registry-auth lors du déploiement.

La commande ressemblerait à ceci :


```Bash

# D'abord, se connecter à Docker Hub DEPUIS le manager
multipass exec manager -- docker login -u <VOTRE_USERNAME> -p <VOTRE_MOT_DE_PASSE_OU_TOKEN>

# Ensuite, déployer avec l'authentification

multipass exec manager -- bash -c "export $(grep -v '^#' .env | xargs) && docker stack deploy --with-registry-auth -c
docker-stack.yml voteapp"
```
Cette option magique `--with-registry-auth` prend les identifiants de connexion du manager et les distribue de manière
sécurisée aux workers pour qu'ils puissent, eux aussi télécharger les images privées.

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quelle est la principale différence entre `docker-compose up` et `docker stack deploy` ?**
   a) `up` est pour le développement, `deploy` est pour la production.
   b) `up` fonctionne sur une seule machine, `deploy` orchestre les services sur un cluster Swarm.
   c) `up` utilise des fichiers YAML, `deploy` utilise des fichiers JSON.
   d) Il n'y a aucune différence, ce sont des alias.

2. **Qu'est-ce que le "Routing Mesh" de Docker Swarm ?**
   a) Un outil pour visualiser les connexions réseau.
   b) Un réseau qui connecte tous les managers entre eux.
   c) Un équilibreur de charge interne qui rend un service accessible via le même port sur n'importe quel nœud du
   cluster.
   d) La politique de sécurité réseau par défaut.

3. **Vous voulez mettre à jour un service en remplaçant 2 conteneurs à la fois, avec une pause de 5 secondes entre
   chaque lot. Quelle commande utiliseriez-vous ?**
   a) `docker service update --image ... --replicas 2 --delay 5s my-service`
   b) `docker service update --image ... --update-parallelism 2 --update-delay 5s my-service`
   c) `docker service scale my-service=2 && sleep 5`
   d) `docker service update --image ... --batch-size 2 --wait 5s my-service`

**Questions Ouvertes :**

4. Expliquez dans vos propres mots pourquoi une stratégie de "rolling update" est cruciale pour les applications en
   production.
5. Si vous avez un service avec 5 répliques et que vous le mettez à jour, combien de conteneurs (anciennes et nouvelles
   versions confondues) peuvent tourner au maximum en même temps pendant la mise à jour si `--update-parallelism` est
   réglé sur 2 ?

---

## Conclusion

Vous êtes maintenant aux commandes ! Vous ne vous contentez plus de construire des clusters, vous les utilisez pour
déployer, gérer et faire évoluer des applications réelles. Vous savez comment lancer un service, comment lui donner plus
de puissance en un instant, et comment le mettre à jour de manière professionnelle, sans interruption. L'utilisation des
stacks vous permet de gérer des applications complexes aussi simplement qu'en local.

Cependant, il reste des questions importantes. Comment nos applications peuvent-elles communiquer de manière sécurisée ?
Comment gérer les mots de passe et les clés d'API sans les écrire en clair dans nos fichiers de configuration ? Comment
gérer la persistance des données dans un monde distribué ? Ce sont les sujets que nous aborderons dans le prochain
module, en plongeant dans les réseaux, les secrets et la gestion des données dans Swarm.

### Suggestions de Projets pour Pratiquer

* **Débutant : Déployer un site statique hautement disponible**
    * **Description :** Déployez un site web statique simple (un `index.html` de votre création) en utilisant l'image
      `nginx`.
    * **Piste Technique :** Créez un `Dockerfile` qui copie votre `index.html` dans une image Nginx. Poussez cette image
      sur Docker Hub. Déployez-la ensuite sur votre Swarm avec 3 répliques. Simulez une panne en arrêtant un des nœuds
      workers (`docker node update --availability drain <node_id>`) et vérifiez que votre site reste accessible.

* **Intermédiaire : Mettre en place un service de "Healthcheck"**
    * **Description :** Déployez un service et configurez une vérification de santé (healthcheck) pour que Swarm puisse
      détecter si l'application à l'intérieur du conteneur est réellement fonctionnelle.
    * **Piste Technique :** Dans le `Dockerfile` d'une petite application web, utilisez l'instruction `HEALTHCHECK`.
      Déployez le service. Modifiez l'application pour qu'elle renvoie une erreur 500 et observez comment Swarm détecte
      que la tâche n'est plus saine et la redémarre.

* **Avancé : Canary Deployment manuel**
    * **Description :** Simulez un "canary deployment" (déploiement canari). C'est une stratégie où l'on déploie une
      nouvelle version sur un très petit nombre d'instances pour la tester avec du trafic réel avant de la généraliser.
    * **Piste Technique :** Déployez `service_v1` avec 5 répliques. Créez un **deuxième service**, `service_v2`, avec la
      nouvelle image et seulement 1 réplique, mais sur le **même réseau** et exposé sur un port différent ou derrière un
      reverse proxy comme Traefik (exploration avancée). Une fois la V2 validée, vous pouvez scaler `service_v2` et
      scaler `service_v1` à 0.