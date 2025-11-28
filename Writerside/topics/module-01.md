# Module 1 : Les Fondations de la Conteneurisation Moderne

Bienvenue dans ce premier module ! Avant de nous lancer à la conquête des orchestrateurs comme Kubernetes, nous devons
nous assurer que nos fondations sont solides comme le roc. Imaginez que vous vous apprêtez à construire un immense
gratte-ciel (votre application en production). Seriez-vous à l'aise de le faire sur un sol instable ? Probablement pas.
Ce module est là pour ça : consolider et approfondir vos connaissances sur Docker et Docker Compose, les fondations
indispensables de tout ce que nous allons bâtir ensuite.

Ce n'est pas une simple révision. C'est une occasion de voir ces outils sous un nouvel angle, celui de la production et
de la préparation à l'orchestration à grande échelle. Préparez-vous à renforcer vos compétences et à poser la première
pierre de votre expertise en orchestration !

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** avec précision le cycle de vie d'un conteneur Docker.
* **Concevoir** une architecture réseau multi-conteneurs simple et sécurisée.
* **Différencier** et **implémenter** les stratégies de persistance de données (volumes et bind mounts).
* **Orchestrer** une application multi-services complète localement avec Docker Compose.
* **Préparer** une application existante pour une future migration vers un orchestrateur de production.

### Notions Abordées et Compétences du REAC

Ce module couvre des compétences essentielles pour un Concepteur Développeur d'Application.

* **Notions :** Images, Conteneurs, Réseaux Docker (Bridge, Host), Stockage persistant (Volumes, Bind mounts),
  Orchestration locale avec Docker Compose.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP1 - Concevoir et développer les composants d'interface utilisateur :** Savoir conteneuriser un front-end pour
      assurer la portabilité.
    * **CCP2 - Concevoir et développer la persistance des données :** Gérer la persistance de la base de données dans un
      environnement conteneurisé.
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Utiliser Docker Compose pour modéliser
      et faire communiquer les différentes couches (front, back, BDD) d'une application.

---

## 1.1. Rappel Stratégique de Docker : Images et Conteneurs

### Le Problème : Le fameux "ça marche sur ma machine !"

Vous avez déjà vécu ça, n'est-ce pas ? Vous passez des jours à développer une fonctionnalité. Tout fonctionne
parfaitement sur votre poste. Vous la livrez, et là, c'est le drame. Votre collègue, ou pire, le serveur de production,
vous répond : "ça ne marche pas !". S'ensuit une longue et frustrante session de débogage pour comprendre que la version
de Python n'est pas la même, qu'une dépendance système manque, etc.

**Comment garantir qu'un environnement de développement soit rigoureusement identique à l'environnement de production ?
**

C'est là que Docker entre en scène. L'analogie la plus simple est celle du **conteneur maritime**. Avant, pour expédier
des marchandises hétéroclites (pianos, bananes, voitures), c'était un cauchemar logistique. L'invention du conteneur
standard a tout changé : peu importe ce qu'il y a dedans, la boîte est la même pour tout le monde, facile à manipuler, à
empiler et à transporter.

Docker fait exactement la même chose pour nos applications.

### La Théorie : La Recette et le Gâteau

En Docker, nous avons deux concepts fondamentaux :

1. **L'Image :** C'est la **recette** de votre application. Un fichier texte, le `Dockerfile`, décrit toutes les étapes
   pour assembler l'environnement : "Prendre un système d'exploitation de base (Ubuntu), installer Python 3.9, copier
   mon code source, installer les dépendances...". Une image est un modèle, elle est en lecture seule (immuable) et ne
   change jamais une fois construite.

2. **Le Conteneur :** C'est le **gâteau** que vous avez cuisiné en suivant la recette. C'est une instance vivante et
   exécutable de votre image. Vous pouvez en créer autant que vous voulez à partir d'une seule image, tout comme vous
   pouvez faire plusieurs gâteaux avec la même recette. Chaque conteneur est isolé des autres et du système hôte.

```plantuml
@startuml
!theme plain
skinparam componentStyle uml2

package "Monde Docker" {
component [Image (Recette)] as Image

package "Conteneurs (Instances)" {
component [Conteneur A] as ContainerA
component [Conteneur B] as ContainerB
component [Conteneur C] as ContainerC
}

Image ..> ContainerA : "instancie"
Image ..> ContainerB : "instancie"
Image ..> ContainerC : "instancie"
}

@enduml
```

### Exemple Concret : "Dockeriser" une application Node.js

Voici une application web "Hello World" très simple en Node.js.

**`app.js`**

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
    res.send('Hello, Futurs Experts en Orchestration !');
});

app.listen(port, () => {
    console.log(`App listening at http://localhost:${port}`);
});
```

**`package.json`**

```json
{
  "name": "simple-app",
  "version": "1.0.0",
  "main": "app.js",
  "dependencies": {
    "express": "^4.17.1"
  }
}
```

Et voici son **`Dockerfile`** (la recette) :

```docker
# Étape 1: Choisir l'image de base (le plat principal)
# On part d'une image Node.js version 18, optimisée et légère
FROM node:18-alpine

# Étape 2: Définir le répertoire de travail dans le conteneur
WORKDIR /usr/src/app

# Étape 3: Copier les fichiers de dépendances
# On copie package.json et package-lock.json d'abord pour profiter du cache Docker
COPY package*.json ./

# Étape 4: Installer les dépendances
RUN npm install

# Étape 5: Copier le reste du code source
COPY . .

# Étape 6: Exposer le port que l'application utilise
EXPOSE 3000

# Étape 7: La commande pour démarrer l'application
CMD [ "node", "app.js" ]
```

<procedure title="Construire et lancer notre première image">

1. **Construire l'image :** Dans votre terminal, à la racine du projet.
   ```bash
   docker build -t hello-docker:1.0 .
   ```
2. **Lancer un conteneur :**
   ```bash
   docker run -p 4000:3000 --name mon-app-web -d hello-docker:1.0
   ```
3. **Vérifier :** Ouvrez votre navigateur à l'adresse `http://localhost:4000`. Vous devriez voir le message !

</procedure>

<br/>

### Exercice 1 : Votre premier `Dockerfile`

Créez une application Python simple avec le framework Flask et écrivez le `Dockerfile` correspondant.

**Fichier `app.py` :**

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Mon premier Dockerfile avec Python !"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**Fichier `requirements.txt` :**

```
Flask==2.0.1
```

**Votre mission :** Écrire le `Dockerfile` qui permet de construire et lancer cette application.

#### Correction exercice 1 {collapsible="true"}

Voici un `Dockerfile` possible pour l'application Flask.

```docker
# Utiliser une image Python officielle et légère
FROM python:3.9-slim

# Définir le répertoire de travail
WORKDIR /app

# Copier le fichier des dépendances
COPY requirements.txt .

# Installer les dépendances
RUN pip install -r requirements.txt

# Copier le code de l'application
COPY app.py .

# Exposer le port 5000
EXPOSE 5000

# Commande pour lancer l'application
CMD ["python", "app.py"]
```

**Commandes pour tester :**

1. `docker build -t python-flask-app:1.0 .`
2. `docker run -p 8080:5000 -d python-flask-app:1.0`
3. Ouvrez `http://localhost:8080` dans votre navigateur.

---

## 1.2. Réseaux Docker : Faire communiquer les conteneurs

### Le Problème : Des conteneurs isolés, c'est bien, mais...

L'isolation, c'est une des grandes forces de Docker. Mais une application moderne est rarement un monolithe isolé. Elle
est souvent composée de plusieurs services : un front-end, un back-end, une base de données, un service de cache...

**Comment faire en sorte que votre conteneur "back-end" puisse parler à votre conteneur "base de données" de manière
sécurisée, sans exposer la base de données au monde extérieur ?**

Imaginez un **immeuble d'appartements**. Chaque appartement (conteneur) est bien isolé des autres. Par défaut, pour
parler à votre voisin, vous devez sortir sur le palier commun (le réseau de l'hôte). Ce n'est pas très sécurisé ni très
pratique. Ne serait-il pas mieux d'avoir un interphone (un réseau privé) qui ne connecte que les appartements qui ont
besoin de se parler ? C'est exactement ce que permettent les réseaux Docker.

### La Théorie : Les différents types d'interphones

Docker offre plusieurs "stratégies d'interphone" (pilotes réseau) :

* **`bridge` (le pont) :** C'est le mode par défaut. Docker crée un réseau privé virtuel sur votre machine. Tous les
  conteneurs lancés sans spécification réseau y sont attachés. Ils peuvent communiquer entre eux en utilisant leur nom
  de conteneur comme nom d'hôte. C'est l'interphone de base de l'immeuble.

* **`host` (l'hôte) :** Le conteneur abandonne son isolation réseau et partage directement l'interface réseau de la
  machine hôte. C'est comme si vous abattiez le mur de votre appartement pour être directement dans le hall d'entrée.
  Très performant, mais dangereux car vous perdez l'isolation.

* **`overlay` (la surcouche) :** Le mode avancé pour connecter des conteneurs qui tournent sur des machines hôtes
  différentes. C'est l'interphone qui connecte plusieurs immeubles entre eux. Nous l'étudierons en détail avec Docker
  Swarm.

<warning>
**Bonne pratique :** Ne jamais utiliser le réseau `bridge` par défaut pour vos applications. Créez toujours un réseau `bridge` personnalisé pour chaque application. Cela fournit une meilleure isolation et un DNS interne qui permet aux conteneurs de se découvrir par leur nom.
</warning>

@startuml
!theme plain

node "Machine Hôte" {

package "Réseau Bridge Personnalisé ('mon-reseau-app')" {
component [Conteneur Web] as Web
component [Conteneur API] as API
}

component [Conteneur BDD]

Web -> API : "http://api:8000"
API -> BDD : "Erreur: Ne peut pas voir BDD"

note right of Web
Le DNS interne résout "api"
en l'IP privée du conteneur API.
end note
}

@enduml

### Exercice 2 : Connecter deux services

Votre mission est de lancer deux conteneurs et de les faire communiquer sur un réseau personnalisé.

1. Un conteneur `nginx`, que nous nommerons `web-server`.
2. Un conteneur `httpd` (Apache), que nous nommerons `api-server`.

Vous devrez :

1. Créer un réseau de type `bridge` nommé `app-network`.
2. Lancer les deux conteneurs en les attachant à ce réseau.
3. Prouver qu'ils peuvent communiquer : exécutez une commande `ping` depuis le conteneur `web-server` vers le conteneur
   `api-server` en utilisant son nom.

#### Correction exercice 2 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créer le réseau :**
   ```bash
   docker network create app-network
   ```
   Vous pouvez vérifier sa création avec `docker network ls`.

2. **Lancer le conteneur Apache (api-server) :**
   ```bash
   docker run -d --name api-server --network app-network httpd:2.4
   ```
   On le lance en premier pour qu'il soit joignable.

3. **Lancer le conteneur Nginx (web-server) et le ping :**
   ```bash
   # D'abord, on lance le serveur Nginx
   docker run -d --name web-server --network app-network -p 8080:80 nginx:latest

   # Ensuite, on utilise `docker exec` pour entrer dans le conteneur et pinger
   docker exec web-server ping api-server
   ```

   La commande `ping` devrait fonctionner et afficher les réponses de l'IP interne du conteneur `api-server`. Cela
   prouve que le DNS interne du réseau `app-network` a correctement résolu le nom `api-server`.

</procedure>

---

## 1.3. Stockage Persistant : Ne perdez plus vos données !

### Le Problème : La mémoire à court terme du conteneur

Imaginez que vous lanciez une base de données PostgreSQL dans un conteneur. Vos utilisateurs ajoutent des données, tout
se passe bien. Puis, pour une mise à jour, vous supprimez l'ancien conteneur pour en lancer un nouveau à partir d'une
image plus récente. Catastrophe ! Toutes les données ont disparu. Pourquoi ?

Parce que par défaut, le système de fichiers d'un conteneur est **éphémère**. Il est lié au cycle de vie du conteneur.
Quand le conteneur est supprimé, ses données le sont aussi.

**Comment faire pour que les données importantes (comme une base de données, des fichiers uploadés par les utilisateurs)
survivent à la suppression et recréation d'un conteneur ?**

L'analogie ici est celle du **sac à dos**. Un randonneur (le conteneur) a des choses dans ses poches (le système de
fichiers du conteneur). S'il change de tenue (le conteneur est recréé), le contenu des poches est perdu. Mais s'il met
ses objets importants (carte, boussole, eau) dans un sac à dos, il peut changer de tenue autant de fois qu'il veut, il
lui suffit de reprendre son sac à dos (le volume persistant).

### La Théorie : Volumes vs. Bind Mounts

Docker nous offre deux types de "sacs à dos" principaux :

1. **Volumes :** C'est la manière **préférée et recommandée** de gérer la persistance. Un volume est un répertoire géré
   par Docker lui-même, stocké dans une partie dédiée du système de fichiers de l'hôte.
    * **Avantages :** Gérés par l'API Docker, indépendants du système d'exploitation hôte, plus performants, plus
      faciles à sauvegarder et à migrer.
    * **Quand l'utiliser ?** Presque toujours ! Pour les données de bases de données, les configurations générées par
      une application, etc.

2. **Bind Mounts (Montages directs) :** Cela consiste à "lier" un fichier ou un répertoire de votre machine hôte
   directement à l'intérieur d'un conteneur.
    * **Avantages :** Utile pour partager du code source en développement (vous modifiez le code sur l'hôte, il est
      instantanément visible dans le conteneur) ou pour partager des fichiers de configuration depuis l'hôte.
    * **Inconvénients :** Dépend de la structure de répertoires de l'hôte, peut poser des problèmes de permissions,
      moins portable.

@startuml
!theme plain

node "Machine Hôte" {
folder "Zone de gestion Docker" {
database "Volume Docker ('db-data')" as vol
}
folder "/home/user/my-project" as host_dir
}

package "Conteneurs" {
component [PostgreSQL] as pg
component [Serveur Web] as web
}

pg <--> vol : "utilise"
web <--> host_dir : "monte"

note bottom of pg
Le conteneur écrit dans `/var/lib/postgresql/data`,
Docker redirige vers le volume `db-data`.
**Portable et géré par Docker.**
end note

note bottom of web
Le conteneur voit le contenu de
`/home/user/my-project` dans `/app`.
**Pratique pour le développement.**
end note

@enduml

### Exercice 3 : Sauver les données d'une base de données

Votre mission est de lancer un conteneur PostgreSQL et de vous assurer que ses données persistent.

1. Créez un volume Docker nommé `pg-data`.
2. Lancez un conteneur PostgreSQL officiel, en montant le volume `pg-data` dans le répertoire où PostgreSQL stocke ses
   données (`/var/lib/postgresql/data`).
3. Connectez-vous à la base de données, créez une table et insérez-y une ligne.
4. Supprimez le conteneur (mais pas le volume !).
5. Relancez un nouveau conteneur PostgreSQL, en attachant le **même** volume `pg-data`.
6. Vérifiez que votre table et vos données sont toujours là.

#### Correction exercice 3 {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Créer le volume :**
   ```bash
   docker volume create pg-data
   ```

2. **Lancer le premier conteneur :**
   ```bash
   docker run -d \
     --name db-instance-1 \
     -e POSTGRES_PASSWORD=mysecretpassword \
     -v pg-data:/var/lib/postgresql/data \
     postgres:13
   ```
    * `-e` définit une variable d'environnement, ici le mot de passe.
    * `-v` monte notre volume `pg-data` à l'intérieur du conteneur.

3. **Créer des données (attendre quelques secondes que la BDD démarre) :**
   ```bash
   docker exec -it db-instance-1 psql -U postgres -c \
   "CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name VARCHAR(50)); \
   INSERT INTO users (name) VALUES ('Alice');"
   ```

4. **Supprimer le conteneur :**
   ```bash
   docker rm -f db-instance-1
   ```

5. **Relancer un nouveau conteneur avec le même volume :**
   ```bash
   docker run -d \
     --name db-instance-2 \
     -e POSTGRES_PASSWORD=mysecretpassword \
     -v pg-data:/var/lib/postgresql/data \
     postgres:13
   ```

6. **Vérifier les données (attendre à nouveau quelques secondes) :**
   ```bash
   docker exec -it db-instance-2 psql -U postgres -c "SELECT * FROM users;"
   ```
   Vous devriez voir la sortie suivante, prouvant que les données ont persisté :
   ```
    id | name
   ----+-------
     1 | Alice
   (1 row)
   ```

</procedure>

---

## 1.4. Docker Compose : L'Orchestre Symphonique local

### Le Problème : Jongler avec les commandes Docker

Nous avons vu comment créer des images, des réseaux, des volumes, et lancer des conteneurs. Mais pour notre
application (front-end, back-end, base de données), la liste de commandes commence à s'allonger dangereusement :

```bash
docker volume create my-app-db-data
docker network create my-app-network
docker run -d --name database --network my-app-network -v my-app-db-data:/var/lib/...
docker run -d --name backend --network my-app-network ...
docker run -d --name frontend --network my-app-network -p 80:80 ...
```

C'est long, difficile à maintenir, et impossible à partager avec des collègues.

**Comment décrire et gérer toute notre application multi-conteneurs de manière simple, déclarative et reproductible ?**

Imaginez que vous êtes un **chef d'orchestre**. Vous pourriez aller voir chaque musicien individuellement (le
violoniste, le trompettiste, le percussionniste) et lui donner ses instructions une par une. Ce serait fastidieux. La
solution est d'écrire une **partition** (`docker-compose.yml`) qui décrit le rôle de chacun. Ensuite, avec une seule
commande (`docker-compose up`), vous donnez le signal et tout l'orchestre se met à jouer en harmonie.

### La Théorie : La partition `docker-compose.yml`

Docker Compose utilise un fichier au format YAML pour décrire l'ensemble de votre application. Les sections principales
sont :

* `version` (obsolète mais souvent présente) : Spécifiait la version de la syntaxe.
* `services` : C'est le cœur du fichier. Chaque "service" est un conteneur de votre application (ex: `api`, `db`,
  `frontend`). On y définit l'image à utiliser, les ports à exposer, les volumes, les réseaux, etc.
* `networks` : Permet de définir les réseaux personnalisés.
* `volumes` : Permet de déclarer les volumes nommés.

```plantuml
@startuml
!theme plain
skinparam rectangle {
roundCorner 10
}

rectangle "docker-compose.yml" as YML {
rectangle "services" {
rectangle "frontend" as Front {
image: "nginx"
ports:

- "80:80"
  }
  rectangle "backend" as Back {
  build: "."
  depends_on:
- "db"
  }
  rectangle "db" as DB {
  image: "postgres"
  volumes:
- "db-data:/..."
  }
  }

  rectangle "volumes" {
  rectangle "db-data" as Vol
  }
  }

Front ..> Back : communique via réseau interne
Back ..> DB : communique via réseau interne
DB ..> Vol : utilise

note right of YML
Une seule commande `docker-compose up`
va créer et connecter tout cet ensemble
de manière cohérente.
end note
@enduml
```

### Exemple Concret : Un `docker-compose.yml` complet

Voici un fichier `docker-compose.yml` pour une application composée d'un backend, et d'un
frontend.

[Le code source est ici](https://github.com/smaloron/formation-swarm-kubernetes/tree/001-docker-compose-example)

```yaml
# Fichier docker-compose.yml
version: '3.8'

services:
  # Service Backend (API Node.js)
  backend:
    build: ./backend  # Indique à Compose de construire l'image depuis le dossier ./backend
    ports:
      - "3000:3000"   # Mappe le port 3000 du conteneur au port 3000 de votre machine
    networks:
      - quote-net

  # Service Frontend (servi par Nginx)
  frontend:
    image: nginx:alpine  # Utilise une image Nginx légère officielle
    volumes:
      # Monte le code du frontend dans le dossier par défaut de Nginx
      - ./frontend:/usr/share/nginx/html:ro
    ports:
      - "8080:80"     # Mappe le port 80 de Nginx au port 8080 de votre machine
    depends_on:
      - backend       # S'assure que le backend démarre avant (note : ne garantit pas qu'il soit prêt)
    networks:
      - quote-net

networks:
  quote-net:
    driver: bridge
```

<procedure title="Lancer l'application avec Docker Compose">

1. Assurez-vous d'avoir la structure de fichiers (`backend/Dockerfile`, `frontend/index.html`, etc.).
2. Dans votre terminal, à la racine du projet où se trouve le `docker-compose.yml`.
   ```bash
   docker-compose up -d --build
   ```
    * `up` : Démarre les services.
    * `-d` : Mode détaché (en arrière-plan).
    * `--build` : Force la reconstruction des images si le code a changé.
3. Pour tout arrêter et nettoyer :
   ```bash
   docker-compose down -v
   ```
    * `down` : Arrête et supprime les conteneurs, réseaux.
    * `-v` : Supprime aussi les volumes nommés déclarés dans le `compose.yml`.

</procedure>

#### Petite amélioration

Créez un fichier `Dockerfile` pour le frontend basé sur une image `Nginx` qui embarque le code de l'application. 
Cette approche possède trois avantages :

- Immutabilité : L'image contient tout ce dont elle a besoin. Une fois construite, elle ne change plus. C'est 
prévisible et fiable.
- Portabilité : Vous pouvez envoyer cette image (mon-frontend:latest) à n'importe quel registre (Docker Hub, etc.) et 
  la déployer n'importe où, sans avoir besoin de copier les sources du frontend.
- Simplicité de déploiement : Il n'y a plus besoin de s'assurer que les fichiers sources sont présents sur le serveur 
  de production. Tout est dans l'image.

#### Correction {collapsible="true"}

**Le Dockerfile**

```docker
# --- Étape 1: L'image finale de production ---
# On utilise une image Nginx très légère et sécurisée comme base.
FROM nginx:1.23-alpine

# Copier les fichiers statiques (HTML, JS) de notre projet
# dans le répertoire par défaut où Nginx sert les fichiers.
# Le premier argument '.' fait référence au contexte de build (le dossier 'frontend/')
# Le second est la destination à l'intérieur du conteneur.
COPY . /usr/share/nginx/html

# Exposer le port 80 (port par défaut de Nginx)
EXPOSE 80

# La commande pour démarrer Nginx est déjà gérée par l'image de base.
# Inutile de rajouter un CMD.
```

**Le fichier Docker compose modifié**

```yml
version: '3.8'

services:
  # Service Backend (API Node.js) - INCHANGÉ
  backend:
    build: ./backend
    ports:
      - "3000:3000"
    networks:
      - quote-net

  # Service Frontend (servi par Nginx) - MODIFIÉ
  frontend:
    # On remplace 'image' et 'volumes' par 'build'
    build: ./frontend   # Construit l'image en utilisant le Dockerfile dans le dossier ./frontend
    ports:
      - "8080:80"
    depends_on:
      - backend
    networks:
      - quote-net

networks:
  quote-net:
    driver: bridge
```


---

## TP de Fin de Module : Déployer une Application de Vote

Mettons tout en pratique ! Nous allons déployer une application de vote complète avec Docker Compose. Elle est composée
de :

* `vote` : Une application web en Python pour voter.
* `result` : Une application web en Node.js pour voir les résultats.
* `worker` : Un service en .NET qui traite les votes.
* `redis` : une file d'attente pour les votes.
* `db` : une base de données PostgreSQL pour stocker les résultats.

```
distributed-vote-app/
├─ docker-compose.yml
├─ .env
├─ db/
│  └─ init.sql
├─ vote/               # Python (Flask)
│  ├─ app.py
│  ├─ requirements.txt
│  └─ Dockerfile
├─ result/             # Node.js (Express)
│  ├─ server.js
│  ├─ package.json
│  └─ Dockerfile
└─ worker/             # .NET (C#)
   ├─ Worker.csproj
   ├─ Program.cs
   └─ Dockerfile
```

Vous pouvez récupérer le code source ici (vous pouvez le cloner ou le
télécharger) : [ici](https://github.com/smaloron/formation-swarm-kubernetes/tree/002-docker-compose-TP)

**Votre mission :**
- Écrire le fichier `docker-compose.yml` qui orchestre ces 5 services.
- Ajouter le fichier .env contenant les infos suivantes 

```
POSTGRES_USER=appuser
POSTGRES_PASSWORD=apppass
POSTGRES_DB=appdb
```

**Cahier des charges :**

1. **Services :** Définissez les 5 services (`vote`, `result`, `worker`, `redis`, `db`).
2. **Images :**
    * Pour `redis` et `db`, utilisez les images officielles (`redis:alpine`, `postgres:9.4`).
    * Pour `vote`, `result`, et `worker`, vous devrez construire les images à partir des `Dockerfile` fournis dans le
      code source.
3. **Réseaux :**
    * Créez un réseau `front-tier` pour la communication `vote -> redis`.
    * Créez un réseau `back-tier` pour la communication `worker -> db` et `result -> db`.
    * Le service `redis` doit être sur `front-tier`.
    * Le service `db` doit être sur `back-tier`.
    * Le service `worker` doit être sur les deux réseaux pour communiquer avec `redis` et `db`.
4. **Ports :**
    * Exposez l'application `vote` sur le port `5100` de votre machine (5000 en iterne).
    * Exposez l'application `result` sur le port `3100` (3000 en interne).
5. **Volumes :**
    * Créez un volume nommé `pgdata` pour la persistance de la base de données PostgreSQL.

C'est un excellent exercice pour manipuler une architecture un peu plus complexe !

### Correction TP de Fin de Module {collapsible="true"}

Voici le fichier `docker-compose.yml` complet pour l'application de vote. Placez-le à la racine du projet que vous avez
cloné.

```yaml
version: "3.9"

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

**Pour lancer l'application :**

```bash
docker compose up -d --build
```

* Allez sur `http://localhost:5100` pour voter.
* Allez sur `http://localhost:3100` pour voir les résultats.

---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quelle est la principale différence entre une image Docker et un conteneur Docker ?**
   a) Il n'y a pas de différence, ce sont des synonymes.
   b) Une image est une instance en cours d'exécution, un conteneur est un modèle en lecture seule.
   c) Un conteneur est une instance en cours d'exécution, une image est un modèle en lecture seule.
   d) Une image contient le code source, un conteneur contient les binaires compilés.

2. **Vous développez une application et souhaitez que les modifications de votre code sur votre machine hôte soient
   immédiatement visibles dans le conteneur, sans avoir à reconstruire l'image. Quelle est la meilleure solution ?**
   a) Utiliser un volume nommé.
   b) Utiliser un bind mount.
   c) Utiliser la commande `docker commit`.
   d) Utiliser le réseau `host`.

3. **Pourquoi est-il recommandé de créer un réseau `bridge` personnalisé pour une application plutôt que d'utiliser
   celui par défaut ?**
   a) C'est plus performant.
   b) Pour fournir une meilleure isolation réseau et bénéficier de la résolution de noms de conteneurs (DNS).
   c) Pour permettre aux conteneurs de communiquer avec l'extérieur.
   d) Parce que le réseau par défaut sera bientôt supprimé de Docker.

**Questions Ouvertes :**

4. Expliquez avec vos propres mots l'analogie du "chef d'orchestre" et de la "partition" pour décrire le rôle de Docker
   Compose.
5. Décrivez un scénario où vous auriez besoin de connecter un conteneur à deux réseaux différents simultanément, comme
   nous l'avons fait pour le service `worker` dans le TP.

---

## Conclusion

Félicitations ! Vous avez revisité et, je l'espère, solidifié les concepts fondamentaux de la conteneurisation. Vous
maîtrisez maintenant les briques essentielles : comment **isoler** une application (image/conteneur), comment les faire
**communiquer** (réseaux), comment leur donner une **mémoire** (volumes) et comment les **organiser** sur une seule
machine (Docker Compose).

Vous avez construit des fondations saines. Mais que se passe-t-il lorsque notre application devient si populaire que
notre unique machine ne suffit plus ? Comment la déployer sur 10, 50, 100 machines, tout en garantissant qu'elle reste
disponible et performante ? C'est le défi de l'**orchestration à grande échelle**, et c'est exactement ce que nous
aborderons dans le prochain module en découvrant notre premier véritable orchestrateur : **Docker Swarm**.

### Suggestions de Projets pour Pratiquer

* **Débutant : Déployer un blog WordPress**
    * **Description :** Mettez en place un blog WordPress complet en utilisant Docker Compose.
    * **Piste Technique :** Créez un `docker-compose.yml` avec deux services : `wordpress` (image officielle) et `db` (
      image `mysql` ou `mariadb`). Utilisez des volumes pour la persistance des données de la base de données et des
      fichiers de WordPress.

* **Intermédiaire : Application de "URL Shortener"**
    * **Description :** Créez une application qui raccourcit les URLs.
    * **Piste Technique :** Composez 3 services : un `frontend` (HTML/JS/CSS servi par Nginx), un `backend` (une API en
      Node.js/Python/Go qui gère la logique) et une base de données `redis` (parfaite pour ce genre de cas d'usage
      clé-valeur). Le frontend appelle le backend, qui lit/écrit dans Redis.

* **Avancé : Stack de monitoring avec TIG (Telegraf, InfluxDB, Grafana)**
    * **Description :** Déployez une stack complète de monitoring pour superviser les conteneurs Docker de votre machine
      hôte.
    * **Piste Technique :** Écrivez un `docker-compose.yml` pour les 3 services : `influxdb` (la base de données
      temporelle), `grafana` (pour la visualisation) et `telegraf` (l'agent qui collecte les métriques). Vous devrez
      utiliser un bind mount pour le socket Docker (`/var/run/docker.sock`) afin que Telegraf puisse collecter les
      métriques, et des volumes pour la persistance d'InfluxDB et de Grafana.