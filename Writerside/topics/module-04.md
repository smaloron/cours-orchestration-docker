# Module 4 : Réseaux, Secrets et Persistance dans Swarm

Félicitations pour avoir maîtrisé le déploiement et la mise à jour d'applications sur Swarm ! Vos services tournent,
scalent et se mettent à jour comme des professionnels. Mais en y regardant de plus près, quelques questions critiques se
posent :

* Dans notre application de vote, comment le service `vote` peut-il parler à `redis` s'ils sont sur des machines
  différentes ?
* Le mot de passe de notre base de données est-il vraiment en sécurité si nous le mettons dans le fichier
  `docker-compose.yml` ?
* Si notre application a besoin d'un fichier de configuration complexe, doit-on reconstruire l'image à chaque
  modification ?

Ce module aborde ces questions fondamentales qui font la différence entre un déploiement "qui marche" et un déploiement
de production robuste, sécurisé et maintenable. Nous allons construire les autoroutes, les coffres-forts et les systèmes
de surveillance de notre usine Swarm.

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Implémenter** des réseaux `overlay` pour permettre une communication sécurisée et isolée entre les services d'un
  cluster.
* **Gérer** des données sensibles (mots de passe, tokens) de manière sécurisée avec les `Secrets` Swarm.
* **Externaliser** les données de configuration non sensibles avec les `Configs` Swarm.
* **Mettre en place** des `Health Checks` pour améliorer la résilience et la détection de pannes applicatives.

### Notions Abordées et Compétences du REAC

Ce module est essentiel pour bâtir des applications fiables et sécurisées.

* **Notions :** Réseau Overlay, Chiffrement du plan de contrôle, Service Discovery, Secrets, Configs, Health Checks (
  vérifications de santé).
* **Compétences associées au titre CDA (exemples) :**
    * **CCP2 - Concevoir et développer la persistance des données :** Sécuriser l'accès aux bases de données en gérant
      les identifiants de connexion de manière professionnelle.
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Maîtriser l'architecture réseau et la
      configuration des différentes couches pour assurer leur communication et leur bon fonctionnement.
    * **CCP4 - Participer à la gestion du cycle de vie d'une application :** Mettre en place des mécanismes de
      surveillance (Health Checks) pour garantir la disponibilité de l'application.

---

## 4.1. Réseaux Overlay Swarm : Les Autoroutes privées du Cluster

### Le Problème : Des îles isolées

Imaginez que chaque machine de votre cluster est une île. Par défaut, un conteneur qui tourne sur l'île A ne sait même
pas que l'île B existe. Comment faire pour qu'un conteneur sur l'île A puisse parler à un conteneur sur l'île B, comme
s'ils étaient voisins ? Et comment s'assurer que leur conversation est privée et que les conteneurs d'une autre
application (un autre archipel) ne peuvent pas les écouter ?

C'est le rôle des réseaux **overlay**. L'analogie est celle d'un **réseau privé virtuel (VPN)** pour vos conteneurs. Un
réseau overlay "recouvre" (overlay) le réseau physique de vos machines pour créer un réseau virtuel privé, accessible
uniquement aux services que vous y connectez. Peu importe sur quelle île (nœud) se trouve un conteneur, s'il est
connecté au VPN "app-network", il peut parler à tous les autres membres de ce VPN.

### La Théorie : La magie du réseau distribué

Quand vous créez un réseau avec `driver: overlay` dans Swarm, plusieurs choses magiques se produisent :

1. **Réseau distribué :** Le réseau n'existe pas sur une seule machine, mais il est "étiré" sur tous les nœuds du
   cluster.
2. **Service Discovery intégré :** C'est le point clé. Vous n'avez plus besoin de connaître l'adresse IP d'un conteneur.
   Swarm fournit un DNS interne. Si votre service s'appelle `database`, n'importe quel conteneur sur le même réseau
   overlay peut le joindre en utilisant simplement le nom d'hôte `database`. Swarm s'occupe de router la requête vers l'
   une des répliques saines du service.
3. **Chiffrement (Encryption) :** Par défaut, tout le trafic qui passe entre les nœuds sur un réseau overlay est
   chiffré, assurant la confidentialité de vos données.

```plantuml
@startuml
!theme plain

node "Nœud Worker 1" as N1 {
  component "[Service API - Tâche 1]" as API1
}

node "Nœud Worker 2" as N2 {
  component "[Service DB - Tâche 1]" as DB1
}

package "Réseau Overlay 'app-net' (VXLAN Tunnel)" {
  API1 <-down-> DB1 : "mysql://db:3306"
}

note right of API1
  API1 résout "db" grâce au
  DNS interne de Swarm, qui
  pointe vers l'IP de DB1.
end note

note bottom
Le trafic entre N1 et N2 est encapsulé et chiffré.
Les conteneurs ne voient pas cette complexité.
end note
@enduml
```

### Exercice 1 : Mettre en place la communication inter-nœuds

1. Créez un réseau overlay nommé `cross-node-net`.
2. Créez un premier service, `service-a`, avec une image `alpine` qui dormira pendant une heure. Connectez-le au réseau
   `cross-node-net`. Forcez-le à se déployer sur un de vos workers (utilisez les contraintes de placement).

```
--constraint 'node.hostname == worker1'
```

3. Créez un deuxième service, `service-b`, identique, mais forcez-le à se déployer sur un **autre** worker.
4. Entrez dans le conteneur de `service-a` et prouvez que vous pouvez pinger `service-b` par son nom.

#### Correction exercice 1 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Récupérez les noms de vos workers :**
   ```bash
   docker node ls
   # Notez les HOSTNAME de deux de vos workers, par ex. 'worker1' et 'worker2'
   ```

2. **Créez le réseau overlay :**
   ```bash
   docker network create --driver overlay cross-node-net
   ```

3. **Déployez les services sur des nœuds spécifiques :**
   ```bash
   # Service A sur worker1
   docker service create --name service-a \
     --network cross-node-net \
     --constraint 'node.hostname == worker1' \
     alpine:latest sh -c "sleep 3600"

   # Service B sur worker2
   docker service create --name service-b \
     --network cross-node-net \
     --constraint 'node.hostname == worker2' \
     alpine:latest sh -c "sleep 3600"
   ```

4. **Vérifiez le placement et trouvez l'ID d'un conteneur de `service-a` :**
   ```bash
   docker service ps service-a
   # Notez l'ID de la tâche, par ex. 'abcdef123456'
   # Le nom du conteneur sera service-a.1.<ID_long>
   docker ps # Sur le worker1 pour trouver le nom exact du conteneur
   ```
   Une méthode plus simple est d'utiliser `docker ps` sur le nœud worker1 pour trouver l'ID du conteneur.

5. **Entrez dans le conteneur et faites un ping :**
   ```bash
   # Depuis le manager, ou directement depuis worker1
   docker exec -it <ID_conteneur_service_a> sh

   # Une fois dans le shell du conteneur :
   / # ping -c 3 service-b
   ```
   Le ping devrait fonctionner, prouvant que la communication inter-nœuds et la résolution de noms fonctionnent
   parfaitement.

</procedure>

---

## 4.2. Gestion des Secrets Swarm : Le Coffre-fort du Cluster

### Le Problème : Un mot de passe sur un post-it

Où mettez-vous le mot de passe de votre base de données ?

- Dans le code source ? 😱 (Visible par tous les développeurs)
- Dans une variable d'environnement dans le `docker-compose.yml` ? 😨 (Stocké en clair dans un fichier versionné)
- Passé en argument de la ligne de commande ? 😫 (Visible dans l'historique du shell)

C'est comme laisser la clé de votre maison sous le paillasson.

**Comment fournir des informations sensibles à un conteneur de manière sécurisée, sans qu'elles soient jamais écrites
sur un disque ou visibles en clair ?**

La solution de Swarm s'appelle les **Secrets**. L'analogie est celle d'une **enveloppe scellée**. Le manager (la banque)
stocke le secret dans son coffre-fort chiffré. Quand un service a besoin du secret, le manager donne au worker une
enveloppe scellée. Le worker la transmet au conteneur, qui est le seul à pouvoir l'ouvrir. L'information n'est jamais
exposée en clair pendant le transport ou au repos.

### La Théorie : Le cycle de vie d'un Secret

1. **Création :** Vous créez un secret (`docker secret create`). Il est envoyé au manager Swarm et stocké de manière
   chiffrée dans la base de données interne du cluster (le log Raft).
2. **Attribution :** Vous déclarez dans la définition de votre service qu'il a accès à ce secret.
3. **Distribution :** Quand le manager planifie une tâche de ce service sur un worker, il envoie le secret au worker via
   une connexion TLS sécurisée.
4. **Accès :** Le worker ne l'écrit **jamais** sur le disque. Il le monte dans le conteneur sous la forme d'un fichier
   dans un système de fichiers en RAM (`tmpfs`) à l'emplacement `/run/secrets/<nom_du_secret>`.
5. **Utilisation :** L'application dans le conteneur doit lire ce fichier pour récupérer la valeur du secret.

L'avantage est immense : le secret n'existe qu'en mémoire dans le conteneur, et de manière chiffrée dans le manager.

### Exercice 2 : Déployer une base de données avec un mot de passe sécurisé

1. Créez un secret contenant le mot de passe de votre base de données.
2. Créez un service `mariadb` qui utilise ce secret pour initialiser son mot de passe root. L'image `mariadb` sait que
   si la variable d'environnement `MARIADB_ROOT_PASSWORD_FILE` est définie, elle doit lire le mot de passe depuis le
   fichier spécifié.
3. Vérifiez que vous pouvez vous connecter à la base de données avec ce mot de passe.

#### Correction exercice 2 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créez le secret :**
   ```bash
   # La commande lit depuis l'entrée standard. Le '-' est important.
   # Tapez votre mot de passe, puis Entrée, puis Ctrl+D.
   printf "mon_mot_de_passe_super_secret" | docker secret create db_root_password -
   ```
   Vérifiez sa création avec `docker secret ls`.

2. **Créez le service MariaDB :**
   ```yaml
   # Créez un fichier docker-compose-db.yml
   version: '3.8'
   services:
     db:
       image: mariadb:10.5
       environment:
         # On dit à MariaDB de lire le mot de passe depuis ce fichier
         MARIADB_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
       secrets:
         # On attache le secret Swarm au service
         - db_root_password
       networks:
         - db-net

   secrets:
     db_root_password:
       external: true # Le secret existe déjà dans Swarm

   networks:
     db-net:
       driver: overlay
   ```
   Déployez-le avec `docker stack deploy -c docker-compose-db.yml mariadb_stack`.

3. **Vérifiez le fonctionnement :**
    * Trouvez sur quel nœud tourne la tâche `mariadb_stack_db` (`docker service ps mariadb_stack_db`).
    * Trouvez l'ID du conteneur sur ce nœud (`docker ps`).
    * Entrez dans le conteneur : `docker exec -it <id_conteneur> bash`.
    * Lisez le secret : `cat /run/secrets/db_root_password`. Vous devriez voir votre mot de passe.
    * Connectez-vous à la BDD :
      ```bash
      # mysql -u root -p
      # Entrez le mot de passe que vous venez de lire
      ```
   La connexion devrait réussir ! Vous avez déployé un service stateful avec un secret géré de manière sécurisée.

</procedure>

---

## 4.3. Gestion des Configurations : Le Tableau d'affichage du Cluster

### Le Problème : La configuration rigide

Votre application utilise un fichier de configuration `my-app.conf` ou un `nginx.conf` très personnalisé. La méthode
classique est de le copier dans l'image Docker avec `COPY` dans le Dockerfile. Mais que se passe-t-il si vous voulez
changer une seule ligne de cette configuration ? Vous devez reconstruire toute l'image, la pousser dans un registre, et
redéployer le service. C'est lent et lourd.

**Comment fournir des fichiers de configuration à un service sans les intégrer dans l'image, afin de pouvoir les mettre
à jour facilement ?**

La solution est `docker config`, qui fonctionne sur le même principe que `docker secret`, mais pour des données **non
sensibles**. C'est le **tableau d'affichage** de l'usine : le manager y affiche les plans et les instructions du jour.
Les workers viennent les consulter et les donnent à leurs conteneurs. Si le manager change une instruction sur le
tableau, elle est propagée aux nouveaux conteneurs.

### Exercice 3 : Déployer un Nginx avec une page d'accueil personnalisée

1. Créez un fichier `index.html` local avec un message de bienvenue personnalisé.
2. Créez un `config` Swarm à partir de ce fichier.
3. Déployez un service `nginx` et dites-lui de monter cette configuration pour remplacer son fichier `index.html` par
   défaut.
4. Vérifiez dans votre navigateur que votre page personnalisée est bien affichée.

#### Correction exercice 3 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créez le fichier de configuration local :**
   ```bash
   echo "<h1>Bienvenue sur mon site Swarm configuré dynamiquement !</h1>" > index.html
   ```

2. **Créez le config Swarm :**
   ```bash
   docker config create my_homepage index.html
   ```
   Vérifiez avec `docker config ls`.

3. **Créez le service Nginx :**
   ```bash
   docker service create --name my-web-server \
     --publish 8080:80 \
     --config source=my_homepage,target=/usr/share/nginx/html/index.html \
     nginx:latest
   ```
    * `--config source=...` : le nom du config Swarm.
    * `...,target=...` : le chemin absolu à l'intérieur du conteneur où le fichier de config doit être monté.

4. **Vérifiez le résultat :**
   Ouvrez votre navigateur à l'adresse `http://<IP_UN_NOEUD>:8080`. Vous devriez voir votre message personnalisé, et non
   la page d'accueil par défaut de Nginx.

</procedure>

---

## 4.4. Health Checks dans Swarm : Le Pouls de l'Application

### Le Problème : Le conteneur "zombie"

`docker ps` vous dit que votre conteneur est `Up`. `docker service ps` dit que la tâche est `Running`. Tout semble
parfait. Pourtant, votre application ne répond plus. Elle est peut-être bloquée dans une boucle infinie, ou a perdu sa
connexion à la base de données. Le conteneur est en vie, mais l'application à l'intérieur est "morte".

**Comment Swarm peut-il savoir si l'application *à l'intérieur* du conteneur est en bonne santé, et pas seulement le
processus du conteneur lui-même ?**

La solution est le **Health Check** (vérification de santé). C'est comme prendre le pouls d'un patient. Le simple fait
qu'il soit allongé dans son lit (le conteneur est `Running`) ne signifie pas qu'il est en vie. Vous vérifiez son pouls
régulièrement. Si le pouls s'arrête, vous lancez une alerte.
Dans Docker, le `HEALTHCHECK` est une commande que vous définissez (généralement dans le `Dockerfile`) et que Docker
exécute périodiquement à l'intérieur du conteneur.

* Si la commande réussit (code de sortie 0), le conteneur est considéré comme `healthy`.
* Si elle échoue, après plusieurs tentatives, il devient `unhealthy`.
  Swarm voit ce changement d'état et va automatiquement arrêter la tâche `unhealthy` et la remplacer par une nouvelle,
  maintenant ainsi la résilience de votre service.

## TP de Fin de Module : Déployer une Stack Web Sécurisée et Robuste

Combinons tout ce que nous avons appris. Nous allons déployer une stack composée de :

* Un service `caddy`, un serveur web moderne qui servira une page statique.
* Un service `postgres`, une base de données.

**Votre mission :**

1. **Le réseau :** Créez un réseau overlay `secure-app-net`. Les deux services doivent y être connectés.
2. **La configuration :** Créez une page `index.html` personnalisée. Créez un `Caddyfile` pour configurer Caddy afin
   qu'il serve cette page. Créez des `configs` Swarm pour ces deux fichiers.
3. **La sécurité :** Créez un `secret` pour le mot de passe de la base de données PostgreSQL.
4. **La robustesse :** Dans le `Dockerfile` de Caddy, ajoutez un `HEALTHCHECK` qui vérifie que le serveur web répond
   bien.
5. **Le déploiement :** Écrivez un fichier `docker-compose.yml` qui assemble tout cela et déployez la stack.

**Fichiers à créer :**

* `index.html` : `<h1>Mon App Sécurisée et Robuste !</h1>`
* `Caddyfile` :
  ```
  :80 {
      root * /var/www/html
      file_server
  }
  ```
* `caddy/Dockerfile` :
  ```docker
  FROM caddy:2-alpine
  # Ajoute un outil pour le healthcheck
  RUN apk add --no-cache curl
  HEALTHCHECK --interval=5s --timeout=3s \
    CMD curl -f http://localhost:80/ || exit 1
  ```

### Correction TP de Fin de Module {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Structure des fichiers :**
   ```
   .
   ├── caddy
   │   └── Dockerfile
   ├── Caddyfile
   ├── docker-compose.yml
   └── index.html
   ```

2. **Créer le secret :**
   ```bash
   printf "superpostgrespassword" | docker secret create pg_password -
   ```

3. **Créer les configs :**
   ```bash
   docker config create caddy_index index.html
   docker config create caddy_config Caddyfile
   ```

4. **Écrire le fichier `docker-compose.yml` :**
   ```yaml
   version: '3.8'

   services:
     web:
       build: ./caddy # Caddy avec le healthcheck
       ports:
         - "8080:80"
       networks:
         - secure-app-net
       configs:
         - source: caddy_index
           target: /var/www/html/index.html
         - source: caddy_config
           target: /etc/caddy/Caddyfile
       deploy:
         replicas: 2
         restart_policy:
           condition: on-failure

     db:
       image: postgres:13
       environment:
         POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
       networks:
         - secure-app-net
       secrets:
         - pg_password
       volumes:
         - db-data:/var/lib/postgresql/data
       deploy:
         replicas: 1

   networks:
     secure-app-net:
       driver: overlay

   secrets:
     pg_password:
       external: true

   configs:
     caddy_index:
       external: true
     caddy_config:
       external: true

   volumes:
     db-data:
   ```

5. **Déployer la stack :**
   ```bash
   docker stack deploy -c docker-compose.yml secureapp
   ```

6. **Vérifier :**
    * `docker stack services secureapp` : tout doit être déployé.
    * Allez sur `http://<IP_UN_NOEUD>:8080` : vous devriez voir votre page personnalisée.
    * Inspectez une tâche du service web : `docker inspect <id_tache_web>`. Vous verrez l'état du Health Check.

</procedure>

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quel est le principal avantage d'un réseau `overlay` par rapport à un réseau `bridge` dans un contexte Swarm ?**
   a) Il est plus rapide sur une seule machine.
   b) Il permet une communication multi-nœuds et inclut la découverte de services par DNS.
   c) Il est plus facile à déboguer avec `ping`.
   d) Il n'a pas besoin de `driver` spécifique.

2. **Où un secret nommé `api_key` est-il accessible à l'intérieur d'un conteneur ?**
   a) Dans la variable d'environnement `$API_KEY`.
   b) Dans le fichier `/etc/secrets/api_key`.
   c) Dans le fichier `/run/secrets/api_key` sur un système de fichiers en mémoire.
   d) Il n'est pas directement accessible, l'application doit utiliser l'API Docker.

3. **Un conteneur d'un service avec un Health Check est dans l'état `Running`, mais l'application interne est gelée.
   Quel sera l'état final de la tâche après quelques minutes ?**
   a) `healthy`
   b) `running (unhealthy)` puis la tâche sera remplacée.
   c) `stopped`
   d) `paused`

**Questions Ouvertes :**

4. Expliquez avec vos propres mots la différence fondamentale de cas d'usage entre `docker secret` et `docker config`.
5. Vous avez un service qui devient `unhealthy` et redémarre en boucle. Quelle serait votre démarche pour diagnostiquer
   le problème ?

---

## Conclusion

Vous avez ajouté trois cordes essentielles à votre arc d'orchestrateur : la maîtrise des réseaux distribués, la gestion
sécurisée des secrets et la configuration dynamique. Vous savez maintenant comment construire des applications qui ne
sont pas seulement fonctionnelles, mais aussi **sûres, flexibles et résilientes**. Vous comprenez que la santé d'un
service va au-delà du simple statut `Running`.

Docker Swarm est un outil formidable : simple, intégré et puissant. Il est parfait pour de nombreuses applications. Mais
l'écosystème de la conteneurisation est dominé par un autre titan, plus complexe mais aussi plus puissant et flexible :
**Kubernetes**. Forts de toutes les connaissances que vous avez acquises sur l'orchestration avec Swarm, vous êtes
maintenant parfaitement préparés à aborder ce nouvel univers. Dans le prochain module, nous ferons nos premiers pas dans
le monde de Kubernetes.

### Suggestions de Projets pour Pratiquer

* **Débutant : Mettre à jour une configuration à chaud**
    * **Description :** Prenez l'exercice 3 (Nginx avec une page personnalisée) et mettez à jour la page d'accueil sans
      redéployer le service.
    * **Piste Technique :** Créez un nouveau `config` avec un contenu différent mais le même nom (vous devrez d'abord
      supprimer l'ancien). Puis, forcez le service à se mettre à jour avec
      `docker service update --config-rm ... --config-add ... my-web-server`. Observez le rolling update qui déploie la
      nouvelle configuration.

* **Intermédiaire : Application multi-secrets**
    * **Description :** Déployez une application (ex: un CMS comme Ghost ou WordPress) qui nécessite plusieurs secrets (
      mot de passe BDD, utilisateur BDD, peut-être une clé API pour un service externe).
    * **Piste Technique :** Créez plusieurs secrets Swarm. Écrivez un `docker-compose.yml` qui les attache tous au
      service applicatif et qui les utilise via des variables d'environnement pointant vers les fichiers de secrets (ex:
      `..._FILE=/run/secrets/...`).

* **Avancé : Intégration d'un reverse-proxy comme Traefik**
    * **Description :** Déployez Traefik en tant que service sur votre Swarm. Traefik peut lire les "labels" Docker pour
      configurer automatiquement le routage vers vos autres services, gérer les certificats TLS, etc.
    * **Piste Technique :** Créez une stack pour Traefik. Déployez un autre service (ex: `whoami`) et ajoutez-lui des
      `labels` dans la section `deploy` de son `docker-compose.yml` pour que Traefik le détecte et crée une route pour
      lui (ex: `http://whoami.localhost`). C'est une première étape vers l'Ingress Control, un concept clé dans
      Kubernetes.