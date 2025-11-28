# Module 2 : Introduction à l'Orchestration et à Docker Swarm

Félicitations ! Dans le module précédent, vous avez maîtrisé l'art d'orchestrer une application complexe... sur une
seule machine. Votre application, déployée avec Docker Compose, fonctionne comme une horloge suisse. Mais un nouveau
problème, un "bon" problème, se présente : votre application est un succès ! Le trafic explose, et votre unique serveur
commence à peiner. Que faire ? Ajouter plus de RAM ? Un processeur plus puissant ? C'est une solution, mais elle a ses
limites.

Et si votre serveur tombait en panne au milieu de la nuit ? Votre application serait inaccessible, vos utilisateurs
mécontents. Il est temps de penser plus grand. Il est temps de passer d'un seul restaurant très performant à une chaîne
de restaurants résiliente et capable d'accueillir des milliers de clients. Bienvenue dans le monde de l'orchestration de
conteneurs !

### Objectifs Pédagogiques

À la fin de ce module, vous serez capable de :

* **Identifier** les limites de Docker Compose pour un environnement de production.
* **Expliquer** les défis majeurs de l'orchestration (scalabilité, haute disponibilité, découverte de services).
* **Décrire** l'architecture de Docker Swarm (Manager, Worker).
* **Définir** les concepts clés de Swarm (Service, Tâche).
* **Initialiser** un cluster Swarm fonctionnel sur plusieurs nœuds.

### Notions Abordées et Compétences du REAC

Ce module introduit des concepts fondamentaux pour le déploiement d'applications robustes.

* **Notions :** Scalabilité, Haute Disponibilité (HA), Résilience, Orchestration, Docker Swarm, Nœud Manager, Nœud
  Worker, Service, Tâche.
* **Compétences associées au titre CDA (exemples) :**
    * **CCP3 - Concevoir et développer une application multicouche répartie :** Comprendre les enjeux du déploiement
      d'une application répartie sur plusieurs machines pour garantir sa disponibilité et sa performance.
    * **Transverse - Travailler dans un environnement collaboratif :** Utiliser des outils d'infrastructure qui
      permettent de standardiser les déploiements et de faciliter la collaboration entre développeurs et ops (DevOps).

---

## 2.1. Les Limites de Docker Compose en Production

### Le Problème : Notre restaurant est victime de son succès

Imaginez que votre application est un restaurant. Avec Docker Compose, vous avez créé une cuisine parfaitement organisée
et efficace. Tout y est : le chef cuisinier (le backend), le serveur (le frontend), le garde-manger (la base de
données). Tout fonctionne à merveille. Mais un soir, un critique gastronomique publie un article élogieux. Soudain, des
centaines de clients se pressent à votre porte. Votre cuisine unique, aussi bien organisée soit-elle, ne peut pas
suivre. Les plats mettent du temps à sortir, les clients s'impatientent. Pire, une panne de courant survient et votre
restaurant doit fermer.

**Comment faire évoluer notre "restaurant" pour servir plus de clients et comment s'assurer qu'il reste ouvert même en
cas de problème ?**

Docker Compose, c'est ce restaurant à cuisine unique. C'est fantastique pour le développement et les petites
applications, mais il n'est pas conçu pour gérer les défis d'une production à grande échelle.

### La Théorie : Les trois murs de Docker Compose

Docker Compose se heurte à trois murs principaux en production :

1. **Scalabilité (Évolutivité) :** Docker Compose fonctionne sur **une seule machine**. Vous pouvez augmenter la taille
   de la machine ("scale-up"), mais cela coûte cher et a des limites physiques. Vous ne pouvez pas facilement répartir
   la charge sur plusieurs machines ("scale-out"). Vous ne pouvez pas ouvrir de nouvelles succursales de votre
   restaurant.

2. **Haute Disponibilité (HA) :** Votre machine hôte est un **SPOF** (Single Point Of Failure - Point unique de
   défaillance). Si cette machine tombe en panne (matériel, OS, réseau), toute votre application s'arrête. Votre unique
   restaurant a fermé à cause de la panne de courant.

3. **Résilience (Auto-guérison) :** Si un de vos conteneurs plante (bug, manque de mémoire), Docker Compose ne fera
   rien. Il ne le redémarrera pas automatiquement. Un de vos cuisiniers fait un malaise, personne ne le remplace
   automatiquement.

```plantuml
@startuml
!theme plain

node "Machine Hôte Unique" {
component "Docker Compose" as DC

package "Application" {
component "Frontend" as Front
component "Backend" as Back
component "DB" as DB
}

DC -- Front
DC -- Back
DC -- DB
}

cloud "Trafic Utilisateurs" as Cloud
Cloud --> DC

note right of DC
**Limites :**

- **Scalabilité :** Lié à la puissance de la machine.
- **Haute Disponibilité :** Si la machine tombe, tout s'arrête.
- **Résilience :** Si un conteneur plante, il reste planté.
  end note

@enduml
```

<br/>

### Exercice 1 : Réflexion sur les limites

Pensez à l'application de vote du TP précédent. Imaginez qu'elle soit utilisée pour une élection nationale. Quels
problèmes concrets poseraient l'utilisation de Docker Compose dans ce contexte ? Listez au moins trois problèmes
spécifiques.

#### Correction exercice 1 {collapsible="true"}

Voici quelques problèmes probables :

1. **Surcharge du service de vote :** Le jour de l'élection, des millions de personnes se connecteraient en même temps.
   Le conteneur `vote` serait incapable de gérer la charge, et le site deviendrait lent ou inaccessible. Avec Compose,
   on ne peut pas facilement ajouter 50 instances du service `vote` sur plusieurs serveurs.
2. **Panne du serveur Redis :** Le conteneur `redis` sert de file d'attente. S'il plante, aucun nouveau vote n'est
   enregistré. Docker Compose ne le redémarrerait pas, provoquant une perte de votes jusqu'à une intervention manuelle.
3. **Maintenance du serveur hôte :** Si le serveur physique a besoin d'une mise à jour de sécurité qui nécessite un
   redémarrage, toute l'application de vote serait interrompue pendant la maintenance, ce qui est inacceptable pour une
   élection.

---

## 2.2. Les Défis de l'Orchestration

### Le Problème : Gérer un festival de musique

Nous avons décidé de ne plus avoir un seul restaurant, mais une chaîne. Ou mieux, un immense **festival de musique**
avec plusieurs scènes (nos serveurs). Gérer un festival est bien plus complexe que de gérer une salle de concert unique.

Le directeur du festival doit répondre à de nombreuses questions :

* Sur quelle scène faire jouer quel groupe ? (Planification / **Scheduling**)
* Comment les festivaliers trouvent-ils la bonne scène ? (Découverte de services / **Service Discovery**)
* Que faire si la foule devient trop grande devant une scène ? (Mise à l'échelle / **Scaling**)
* Comment gérer l'accès aux zones VIP et aux coulisses ? (Gestion des secrets)
* Que faire si les plombs sautent sur une scène ? (Tolérance aux pannes / **Fault Tolerance**)

**Comment automatiser la gestion de toutes ces complexités pour notre application répartie sur plusieurs machines ?**
C'est le rôle d'un orchestrateur.

### La Théorie : Les 5 piliers de l'orchestration

Un orchestrateur de conteneurs est un "directeur de festival" automatique. Ses responsabilités principales sont :

1. **Planification (Scheduling) :** Décider intelligemment sur quel serveur (nœud) un conteneur doit être démarré, en
   fonction des ressources disponibles (CPU, RAM).
2. **Découverte de services et équilibrage de charge (Service Discovery & Load Balancing) :** Fournir un point d'accès
   unique et stable pour un service (par exemple, `http://backend`), même s'il est composé de 10 conteneurs répartis sur
   5 machines. L'orchestrateur se charge de rediriger le trafic vers un conteneur en bonne santé.
3. **Auto-guérison (Self-healing) :** Surveiller en permanence l'état des conteneurs. Si l'un d'eux plante,
   l'orchestrateur le redémarre automatiquement, potentiellement sur une autre machine.
4. **Mise à l'échelle (Scaling) :** Augmenter ou diminuer le nombre de conteneurs pour un service donné, en une seule
   commande, pour s'adapter à la charge.
5. **Mises à jour sans interruption (Rolling Updates) :** Mettre à jour une application en remplaçant les anciens
   conteneurs par les nouveaux de manière progressive, sans jamais interrompre le service pour l'utilisateur final.

---

## 2.3. Introduction à Docker Swarm

### Le Problème : Quel outil choisir pour orchestrer ?

Il existe plusieurs orchestrateurs, le plus célèbre étant Kubernetes. Cependant, Kubernetes peut être complexe à
appréhender au début. N'y a-t-il pas une première étape plus simple, une transition douce depuis Docker Compose ?

La réponse est oui : **Docker Swarm**.

Imaginez une **ruche**. La ruche a un objectif : produire du miel (faire tourner notre application). Elle est composée
de deux types d'abeilles :

* La **reine** (le **Manager**) : Elle ne fait pas le travail elle-même, mais elle sait ce qui doit être fait. Elle
  maintient l'état désiré de la ruche ("Je veux 100 ouvrières qui butinent", "Je veux 50 gardiennes à l'entrée"). Elle
  donne les ordres.
* Les **ouvrières** (les **Workers**) : Elles reçoivent les ordres de la reine et les exécutent. Elles butinent,
  construisent les alvéoles, etc. Elles rapportent leur état à la reine.

Docker Swarm fonctionne exactement sur ce principe. C'est l'outil d'orchestration intégré directement à Docker, ce qui
le rend très simple à mettre en place.

### La Théorie : L'architecture de Swarm

* **Cluster :** L'ensemble des machines (nœuds) qui forment la ruche.
* **Nœud (Node) :** Une machine (physique ou virtuelle) qui fait partie du cluster.
* **Nœud Manager :** Le cerveau du cluster. Il reçoit vos commandes (ex: `docker service create...`), prend les
  décisions de planification, et maintient l'état désiré du cluster. Pour la haute disponibilité, on a souvent plusieurs
  managers (une reine et ses dauphines).
* **Nœud Worker :** Le muscle du cluster. Il exécute les conteneurs que le manager lui assigne.
* **Service :** La définition d'une application que l'on veut faire tourner. C'est l'état désiré que l'on donne au
  manager (ex: "Je veux 3 répliques du serveur Nginx version 1.19, sur le port 80").
* **Tâche (Task) :** Une instance de conteneur qui tourne sur un worker et qui fait partie d'un service. Si un service a
  3 répliques, il y aura 3 tâches (donc 3 conteneurs) qui tournent quelque part dans le cluster.

```plantuml
@startuml
!theme plain

node "Cluster Docker Swarm" {

node "Managers" {
component "Manager (Leader)" as M1
component "Manager (Follower)" as M2
M1 -- M2 : "Raft Consensus"
}

node "Workers" {
component "Worker 1" as W1
component "Worker 2" as W2
component "Worker 3" as W3
}

M1 --> W1 : "Déploie Tâche A1"
M1 --> W2 : "Déploie Tâche A2"
M1 --> W3 : "Déploie Tâche B1"

W1 ..> M1 : "Rapport d'état"
W2 ..> M1 : "Rapport d'état"
W3 ..> M1 : "Rapport d'état"
}

actor "Développeur" as Dev
Dev --> M1 : "docker service create --replicas 2 service-A\ndocker service create --replicas 1 service-B"

note right of W1
**Tâche A1**
(Conteneur du Service A)
end note
note right of W2
**Tâche A2**
(Conteneur du Service A)
end note
note right of W3
**Tâche B1**
(Conteneur du Service B)
end note

@enduml
```

<warning>

**Important :** Le développeur ou l'administrateur parle **toujours** au Manager. Jamais directement aux Workers. Le
Manager est le seul point d'entrée pour gérer le cluster.

</warning>

---

## 2.4. Initialisation d'un Cluster Swarm

### Le Problème : Comment construire notre ruche ?

La théorie, c'est bien, mais comment transformer nos machines Docker indépendantes en un cluster Swarm cohérent ?
Comment la reine recrute-t-elle ses premières ouvrières ?

C'est étonnamment simple. Le processus se fait en deux étapes :

1. **Désigner la première reine :** On choisit une machine pour devenir le premier manager.
2. **Recruter les autres :** Le manager va générer une "invitation secrète" (un token). Toutes les autres machines (
   workers ou autres managers) utiliseront cette invitation pour rejoindre la ruche.

### La Pratique : Les commandes `init` et `join`

Imaginons que vous ayez accès à plusieurs machines avec Docker installé (par exemple, des machines virtuelles).

<procedure title="Initialiser un cluster Swarm">

1. **Sur la machine choisie pour être le premier manager**, lancez cette commande :
   ```bash
   # L'option --advertise-addr permet de spécifier l'IP que les autres
   # noeuds utiliseront pour contacter ce manager.
   # Remplacez <IP_DU_MANAGER> par l'IP de votre machine.
   docker swarm init --advertise-addr <IP_DU_MANAGER>
   ```

2. **Analysez la sortie.** Docker va vous donner une commande à copier-coller, qui contient le token secret. Elle
   ressemblera à ça :
   ```
   Swarm initialized: current node (dxn1k...) is now a manager.

   To add a worker to this swarm, run the following command:

       docker swarm join --token SWMTKN-1-abc...xyz <IP_DU_MANAGER>:2377

   To add a manager to this swarm, run 'docker swarm join-token manager' 
   and follow the instructions.
   ```

3. **Sur chaque machine que vous voulez ajouter comme worker**, collez et exécutez la commande fournie à l'étape 2.
   ```bash
   docker swarm join --token SWMTKN-1-abc...xyz <IP_DU_MANAGER>:2377
   ```
   Le worker affichera : `This node joined a swarm as a worker.`

4. **De retour sur le manager**, vous pouvez vérifier l'état de votre cluster :
   ```bash
   docker node ls
   ```
   La sortie listera tous les nœuds (managers et workers) de votre cluster.

</procedure>

Et voilà ! Votre cluster est prêt. C'est aussi simple que ça.

### Exercice Pratique : Initialiser un mini-cluster

Pour cet exercice, vous aurez besoin de 2 ou 3 machines avec Docker. Si vous n'avez pas plusieurs serveurs, vous pouvez
utiliser des machines virtuelles (avec VirtualBox ou autre) ou un service comme Play with
Docker ([https://labs.play-with-docker.com/](https://labs.play-with-docker.com/)) qui fournit des terminaux Docker en
ligne gratuitement (**quand le service n'est pas saturé**).

**Votre mission :**

1. Créez un cluster avec **un manager** et **deux workers**.
2. Désignez l'un des workers pour qu'il devienne également un manager (on parle de "promouvoir" un nœud).
3. Vérifiez que vous avez bien deux managers et un worker à la fin.

<procedure title="Mise en place des VM avec Virtualbox et Vagrant">
<step>
[Télécharger et installer virtualbox ](https://www.virtualbox.org/wiki/Downloads)
</step>

<step>
[Télécharger et installer Vagrant](https://developer.hashicorp.com/vagrant/install)
</step>

<step>
Créer un fichier nommé `Vagrantfile` à la racine du projet

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

# Le nombre total de machines que nous voulons
TOTAL_NODES = 3

Vagrant.configure("2") do |config|
  # On utilise une image Ubuntu standard et légère
  config.vm.box = "ubuntu/focal64"
  
  config.vm.provider "virtualbox" do |vb|
      # Allouer 512MB de RAM à chaque VM
      vb.memory = "512"
      # Allouer 2 CPUs pour de meilleures performances si possible
      vb.cpus = 2
  end

  # Provisionnement : installer Docker sur chaque machine lors de sa création
  config.vm.provision "shell", inline: <<-SHELL
    echo "--- Installation de Docker ---"
    apt-get update
    apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
    apt-get update
    apt-get install -y docker-ce docker-ce-cli containerd.io
    # Permettre à l'utilisateur 'vagrant' d'utiliser docker sans 'sudo'
    usermod -aG docker vagrant
    echo "--- Docker installé ---"
  SHELL

  # Boucle pour définir nos 3 machines virtuelles
  (1..TOTAL_NODES).each do |i|
    config.vm.define "node#{i}" do |node|
      # Donner un nom d'hôte clair à chaque machine (node1, node2, node3)
      node.vm.hostname = "node#{i}"
      # Créer un réseau privé pour que les machines puissent communiquer entre elles
      # C'est crucial pour Swarm !
      node.vm.network "private_network", ip: "192.168.56.#{10 + i}"
    end
  end
end
```

</step>

<step>
Depuis le terminal dans le dossier racine lancer la commande suivante :

```bash
vagrant up
```

</step>

<step>

Vagrant va maintenant :

- Télécharger l'image Ubuntu (si ce n'est pas déjà fait).
- Créer trois machines virtuelles (node1, node2, node3).
- Leur assigner les adresses IP 192.168.56.11, 192.168.56.12, et 192.168.56.13.
- Installer automatiquement Docker sur chacune d'elles.

Cette étape peut prendre plusieurs minutes. Une fois terminée, vos trois nœuds sont prêts.
</step>

<step>

Pour travailler sur une VM, il faut ouvrir une session ssh comme ceci :

```bash
vagrant ssh node1
```

Où `node1` est le nom d'une des VM générée par Vagrant

<note>

Pour quitter la session ssh on utilise la commande `exit`.

Pour arrêter les VM : `vagrant halt`.

Pour détruire les VM : `vagrant destroy -f`

</note>

</step>
</procedure>

<procedure title="Utiliser Docker dans Docker (DinD)" type="steps">

Pour les besoins de la formation, nous avons besoin de simuler des environnements d'exécution complexes.
La solution de la virtualisation est intéressante pour son "réalisme", mais elle possède les limites suivantes :

- Lenteur au premier lancement (il faut installer et provisionner un OS complet pour chaque VM)
- Consommation de ressources

Un alternative moins réaliste, mais plus légère consiste à faire tourner de conteurs Docker dans Docker.
<step>
Créer un fichier yml décrivant notre infrastructure.

```yaml
# docker-compose-swarm.yml
version: '3.8'

services:
  manager:
    image: docker:24.0-dind # Image multi-architecture qui fonctionne sur ARM
    container_name: manager
    privileged: true # Nécessaire pour que Docker puisse tourner dans Docker
    networks:
      swarm-net:
        ipv4_address: 172.20.0.10

  worker1:
    image: docker:24.0-dind
    container_name: worker1
    privileged: true
    networks:
      swarm-net:
        ipv4_address: 172.20.0.11

  worker2:
    image: docker:24.0-dind
    container_name: worker2
    privileged: true
    networks:
      swarm-net:
        ipv4_address: 172.20.0.12

networks:
  swarm-net:
    driver: bridge
    ipam:
      config:
        # Traditionnellement, on utilise /16 pour fixer les 16 premiers bits de l'adresse
        # Ici /24 suffit amplement et laisse 8 bits pour adresser les conteneurs.
        - subnet: 172.20.0.0/24
```

</step>

<step>

Instancier les conteneurs avec la commande suivante :

```bash
docker compose -f docker-compose-swarm.yml up -d 
```

</step>

<step>

Pour exécuter une commande Docker sur un conteneur, nous utiliserons exec comme ceci :

```bash
docker exec {nom du conteneur} docker {commande Docker exécuté sur le Docker du conteneur}
```

Par exemple

```bash
docker exec manager docker swarm init --advertise-addr 172.20.0.10
```

</step>

<warning title="Le Danger Critique de l'Utilisation du Mode --privileged en Production">

Lancer un conteneur avec --privileged équivaut à donner un accès root complet et sans restriction à la machine hôte.
C'est une brèche de sécurité béante qui expose l'ensemble de notre infrastructure à des risques inacceptables.

1. **Qu'est-ce que le mode --privileged ?**   
   Par défaut, Docker applique de nombreuses restrictions de sécurité à un conteneur pour l'isoler de la machine hôte et
   des autres conteneurs. Il limite notamment les appels système autorisés (via seccomp), les capacités du noyau (
   capabilities), et l'accès aux périphériques (/dev).

L'option --privileged désactive la quasi-totalité de ces mécanismes d'isolation. Un conteneur lancé avec ce flag obtient
des privilèges quasi-identiques à ceux d'un processus exécuté directement sur l'hôte en tant que root.

2. **Les Dangers Concrets en Production**   
   Utiliser ce flag, même pour une raison qui semble légitime, revient à créer une porte dérobée vers votre serveur.

- Évasion de Conteneur Garantie : Un attaquant qui compromet l'application à l'intérieur d'un conteneur privilégié
  peut très facilement "s'échapper" et prendre le contrôle total de la machine hôte. Il peut, par exemple :
  Monter le disque dur de l'hôte (mount /dev/sda1 /mnt) et lire/écrire n'importe quel fichier.
  Charger des modules malveillants dans le noyau de l'hôte.
  Accéder et manipuler la mémoire de tous les autres processus, y compris les autres conteneurs.
- Annulation de Tout l'Intérêt de la Conteneurisation : Le but principal des conteneurs est l'isolation. Le mode
  --privileged détruit cette isolation. Si vous utilisez ce flag, vous perdez tous les bénéfices de sécurité que Docker
  est censé vous apporter.
- Contrôle Total du Réseau et du Noyau : Un conteneur privilégié peut reconfigurer les règles iptables de l'hôte,
  sniffer tout le trafic réseau du serveur, arrêter des services critiques, ou même provoquer un "kernel panic" pour
  faire planter le serveur.
- Surface d'Attaque Multipliée : Une simple vulnérabilité dans une bibliothèque de votre application (ex: Log4Shell,
  une faille dans Nginx, etc.) devient une vulnérabilité critique pour l'ensemble de votre infrastructure, et non plus
  seulement pour le conteneur.

</warning>
</procedure>

#### La solution Multipass

Multipass est un outil en ligne de commande développé par Canonical (l'entreprise derrière Ubuntu) qui permet de lancer,
gérer et supprimer des machines virtuelles Ubuntu en quelques secondes. Il est conçu pour être extrêmement simple et
rapide, agissant comme un "terminal Linux" à la demande sur Windows, macOS ou Linux, idéal pour les développeurs et les
tests rapides.

<h3>Pourquoi est-il parfait pour tester un cluster Swarm en formation ?</h3>
Multipass est particulièrement adapté à cet usage, car il élimine toute la complexité liée à l'infrastructure pour se
concentrer sur l'apprentissage de Swarm :

- Rapidité et Simplicité : En quelques commandes simples (multipass launch ...), on peut créer les 3 ou 5
  machines nécessaires à un cluster. Il n'y a pas besoin de télécharger des images ISO ou de passer par de lourdes
  interfaces graphiques, ce qui permet de démarrer un exercice plus rapidement.
- Réseau Simplifié : Par défaut, toutes les machines virtuelles lancées par Multipass sont sur le même réseau privé et
  peuvent communiquer entre elles. C'est un avantage énorme qui évite la configuration manuelle et souvent complexe des
  réseaux virtuels, un point de blocage fréquent dans les formations.
- Environnement Propre et Reproductible : Si une erreur est commise, il est trivial de détruire (multipass delete) et de
  recréer les machines pour recommencer à zéro. Cela encourage l'expérimentation sans crainte de "casser" durablement son
  environnement.

En résumé, Multipass fournit l'infrastructure d'un mini-datacenter local de manière quasi-instantanée, nous permettant
de nous focaliser à 100% sur les commandes et les concepts de Docker Swarm.

<procedure title="Virtualisation avec Multipass">

<step>

Télécharger et installer Multipass

[Lien vers l'installation](https://canonical.com/multipass/install)

Avec Mac OS, il est possible d'utiliser Homebrew

```bash
brew install multipass
```
</step>

<step>

Lancement d'une VM (ubuntu LTS par défaut)

```bash
multipass launch --name <nom de la vm>
```

Les options `--cpu`, `--memory`, `--disk` permettent d'allouer des ressources à une VM.
Par défaut Multipass alloue 1 cpu, 1 Go de ram et 5 Go de disque

</step>

<step>

Installation de Docker sur la VM

```bash
echo "Installation de Docker"
multipass exec docker-vm -- bash -c "curl -fsSL https://get.docker.com | sudo sh"

echo "Ajout de l'utilisateur au groupe docker"
multipass exec docker-vm -- sudo usermod -aG docker ubuntu

echo "Redémarrage de le VM"
multipass restart docker-vm
```

Où docker-vm est le nom de votre VM

</step>

<step>

Exécuter des commandes sur une VM

Il y a deux solutions :

**Se connecter à la VM dans un terminal**

```bash
multipass shell <nom de la VM>
```

`exit`pour sortir de la VM

**Exécuter une commande sur la VM depuis la machine hôte**

```bash
multipass exec <nom de la vm> -- <commande à exécuter>
```
</step>

<step>

Obtenir des informations sur une VM

```bash
multipass info <nom de la vm>
```

```
seb@mac formation-swarm % multipass info manager 
Name:           manager
State:          Running
Snapshots:      0
IPv4:           192.168.64.11
                172.17.0.1
                172.18.0.1
Release:        Ubuntu 24.04.3 LTS
Image hash:     499fa6088985 (Ubuntu 24.04 LTS)
CPU(s):         2
Load:           0.09 0.03 0.01
Disk usage:     2.9GiB out of 9.6GiB
Memory usage:   338.2MiB out of 1.9GiB
Mounts:         --
```



</step>
</procedure>

#### Correction Exercice Pratique {collapsible="true"}

<procedure title="Étapes de la solution">

1. **Choisissez votre premier nœud (manager) pour être le manager.** Obtenez son adresse IP (ex: `192.168.1.10`).
   ```bash
   # Sur manager
   docker swarm init --advertise-addr 192.168.56.11
   ```
   Copiez la commande `docker swarm join ...` qui est affichée.

2. **Connectez-vous à vos deux autres nœuds (node2 et node3) et faites-les rejoindre le cluster en tant que workers.**
   ```bash
   # Sur worker 1
   docker swarm join --token <VOTRE_TOKEN> 192.168.56.11:2377

   # Sur worker 2
   docker swarm join --token <VOTRE_TOKEN> 192.168.56.11:2377
   ```

3. **De retour sur le manager , vérifiez l'état du cluster.**
   ```bash
   # Sur manager
   docker node ls
   ```
   La sortie devrait montrer un manager (Leader) et deux workers. Notez l'ID ou le HOSTNAME du nœud que vous voulez
   promouvoir (par exemple, `worker2`).

4. **Promouvez le worker `worker2` au rang de manager.**
   ```bash
   # Sur worker2
   docker node promote worker2 
   ```

5. **Vérifiez à nouveau l'état du cluster.**
   ```bash
   # Sur node1
   docker node ls
   ```
   La sortie devrait maintenant montrer deux managers (un Leader, un Reachable) et un seul worker.
   ```
   ID                            HOSTNAME     STATUS    AVAILABILITY   MANAGER STATUS
   a1b2c3d4e5f6 *                manager      Ready     Active         Leader
   g7h8i9j0k1l2                  worker2      Ready     Active         Reachable
   m3n4o5p6q7r8                  worker1      Ready     Active         
   ```

</procedure>

---

### Astuce avec DinD

Préfixer toutes les commandes docker avec `docker exec manager` peut vite devenir fastidieux.
Heureusement, il existe une astuce pour définir un contexte d'exécution de nos commandes et éviter ainsi de trop
solliciter nos pauvres petits doigts.

<procedure title="Création d'un contexte docker pour DinD">

<step>

**Modifier `docker-compose-swarm.yaml`**

Pour commencer, il faut que le conteneur "manager" expose le port du daemon docker. On en profitera également pour
désactiver la sécurité TLS et éviter ainsi d'avoir à gérer des certificats sur un environnement qui de toute façn
n'est pas du tout conçu pour la production, je le rappelle.

```yaml
services:
  manager:
    image: docker:24.0-dind
    container_name: manager
    privileged: true
    # DEBUT DE L'AJOUT
    environment:
      - DOCKER_TLS_CERTDIR="" # Désactive TLS pour un labo local simple
    ports:
      - "2375:2375" # Expose le port non-sécurisé du démon Docker
    # FIN DE L'AJOUT
    networks:
      swarm-net:
        ipv4_address: 172.20.0.10
```

</step>

<step>

**Redémarrer l'environnement**

```bash
docker-compose down -v && docker-compose up -d
```

</step>

<step>

**Créer un contexte**

```bash
docker context create swarm-lab --docker "host=tcp://localhost:2375"
```

</step>

<step>

**Activer ce contexte**

```bash
docker context use swarm-lab
```

La CLI docker locale parle maintenant directement au démon Docker du conteneur manager !
Il n'y a plus besoin de `docker exec` pour passer des commandes au manager.
</step>

<note>

Pour revenir au contexte local

```bash
docker context use default
```

</note>
</procedure>




---

## Auto-évaluation

Testez vos connaissances ! Les réponses se trouvent à la fin de tout le support de formation.

**Questions à Choix Multiple :**

1. **Quel est le principal avantage d'un orchestrateur par rapport à Docker Compose pour la production ?**
   a) Il permet d'écrire des Dockerfiles plus simples.
   b) Il gère les applications sur un cluster de plusieurs machines, offrant scalabilité et haute disponibilité.
   c) Il est plus rapide pour construire des images Docker.
   d) Il n'a pas besoin de fichiers YAML.

2. **Dans l'architecture Docker Swarm, quel est le rôle d'un nœud Worker ?**
   a) Prendre des décisions sur où déployer les conteneurs.
   b) Exécuter les conteneurs (tâches) qui lui sont assignés par un manager.
   c) Stocker l'état désiré de l'ensemble du cluster.
   d) Accepter les commandes de l'utilisateur via la CLI Docker.

3. **Vous exécutez la commande `docker service scale web=5`. Qu'est-ce que cela signifie pour le manager Swarm ?**
   a) Il va créer 5 nouveaux services web.
   b) L'état désiré pour le service "web" est maintenant d'avoir 5 tâches (conteneurs) en cours d'exécution.
   c) Il va mettre à jour l'image du service "web" 5 fois.
   d) Il va créer un cluster de 5 machines.

**Questions Ouvertes :**

4. Expliquez le concept d'auto-guérison ("self-healing") avec l'analogie de votre choix (autre que celle du festival ou
   du restaurant).
5. Pourquoi est-il important d'avoir plusieurs nœuds Manager dans un cluster Swarm de production ? Quel problème cela
   résout-il ?

---

## Conclusion

Vous venez de faire un pas de géant ! Vous comprenez maintenant **pourquoi** l'orchestration est indispensable et *
*comment** elle résout les problèmes que Docker Compose ne peut adresser. Vous avez découvert Docker Swarm, une solution
élégante et intégrée pour transformer un groupe de machines en une seule entité de calcul puissante et résiliente.

Vous avez même construit votre premier cluster ! Il est pour l'instant vide, mais il est prêt à travailler. Dans le
prochain module, nous allons lui donner du travail. Nous allons apprendre à déployer des applications sur notre Swarm, à
les mettre à l'échelle en un clin d'œil et à les mettre à jour sans que personne ne s'en aperçoive. Préparez-vous à
donner vie à votre cluster !

### Suggestions de Projets pour Pratiquer

* **Débutant : Script d'automatisation de cluster**
    * **Description :** Si vous utilisez des VMs, écrivez un petit script shell (Bash) qui automatise la création d'un
      cluster Swarm de 1 manager et 2 workers.
    * **Piste Technique :** Le script pourrait utiliser `vagrant` ou `multipass` pour créer les VMs, puis utiliser `ssh`
      pour exécuter les commandes `docker swarm init` et `docker swarm join` à distance. C'est un excellent exercice
      pour s'entraîner à l'automatisation.

* **Intermédiaire : Comprendre la tolérance de panne des managers**
    * **Description :** Mettez en place un cluster avec 3 managers et 1 worker. Simulez une panne du manager Leader.
    * **Piste Technique :** Après avoir lancé `docker node ls` pour voir qui est le Leader, arrêtez la VM ou le
      conteneur de ce manager. Relancez `docker node ls` depuis un autre manager. Observez qu'un nouveau Leader a été
      élu. Documentez ce que vous observez.

* **Avancé : Comparaison des performances réseau**
    * **Description :** Comparez les performances réseau entre un réseau `bridge` de Docker Compose sur une seule
      machine et le réseau `overlay` par défaut de Swarm entre deux machines.
    * **Piste Technique :** Utilisez un outil comme `iperf3` dans deux conteneurs. Lancez-le d'abord avec Docker
      Compose. Ensuite, créez un service `iperf3` sur votre Swarm et assurez-vous que les deux conteneurs sont sur des
      nœuds différents (`docker service ps ...`). Mesurez et comparez la bande passante. Cela vous donnera une idée du
      surcoût (overhead) du réseau overlay.