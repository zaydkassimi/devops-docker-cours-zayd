# Docker — Conteneurisation : résumé du cours

Résumé structuré du support de cours « Docker — Conteneurisation » d'Imane Chlioui (35 diapositives), pour réviser avant l'examen.

Plan du cours :

1. Pourquoi les conteneurs ?
2. L'architecture de Docker : images, couches, registres
3. Les commandes essentielles
4. Construire ses images : le Dockerfile
5. Données, réseaux et Docker Compose
6. Partager sur Docker Hub

---

## 01 — Pourquoi les conteneurs ?

### « Ça marche sur ma machine… »

Trois problèmes quand on déploie une application sans conteneur :

- **Des environnements différents** : système, versions du langage, bibliothèques, variables de configuration. La moindre différence casse l'application.
- **Une installation fastidieuse** : mettre en place un projet demande des heures de procédure, souvent incomplète et vite obsolète.
- **Des conflits entre applications** : deux applications d'un même serveur exigent des versions incompatibles d'une même dépendance.

### Qu'est-ce qu'un conteneur ?

Un conteneur est un **processus isolé** qui embarque l'application et tout ce dont elle a besoin pour s'exécuter : bibliothèques, outils, fichiers de configuration.

**L'analogie du conteneur maritime** : une boîte standard qui se charge sur n'importe quel navire, train ou camion, quel que soit son contenu. De même, un conteneur Docker tourne sur n'importe quelle machine équipée de Docker.

**Ce qu'il garantit** : le même comportement sur le poste du développeur, en test et en production. On livre l'environnement avec le code.

### Conteneur ou machine virtuelle ?

| Critère | Machine virtuelle | Conteneur |
|---|---|---|
| Démarrage | De l'ordre de la minute | De l'ordre de la seconde |
| Taille | Plusieurs gigaoctets | Quelques mégaoctets à quelques centaines |
| Isolation | Forte : un noyau par VM | Plus légère : noyau partagé |

Un conteneur n'est pas une machine : c'est un processus Linux ordinaire, que le noyau isole et limite grâce à trois mécanismes.

### Sous le capot : ce que fait le noyau

- **Namespaces : isoler.** Le conteneur a sa propre vue du système : ses processus (PID), son réseau, ses points de montage, son nom d'hôte, ses utilisateurs. Il ne voit pas les autres.
- **cgroups : limiter.** Les control groups plafonnent les ressources : mémoire, processeur, entrées-sorties. Un conteneur ne peut pas affamer les autres.
- **Système de fichiers en couches.** Un système de fichiers « union » (overlay) empile des couches en lecture seule et une couche d'écriture : c'est ce qui rend les images légères.

### Une brève histoire des conteneurs

| Année | Événement |
|---|---|
| 1979 | `chroot` sous Unix : changer la racine visible par un processus. |
| 2000–2008 | FreeBSD Jails, Solaris Zones, puis namespaces et cgroups dans Linux ; LXC en 2008. |
| 2013 | Solomon Hykes présente Docker, développé chez dotCloud : les conteneurs deviennent simples à utiliser. |
| 2014 | Google publie Kubernetes, pour orchestrer des conteneurs sur des grappes de machines. |
| 2015 | Création de l'Open Container Initiative (OCI) : formats d'image et d'exécution standardisés. |
| Aujourd'hui | Le conteneur est l'unité de livraison standard : CI/CD, cloud, Kubernetes. |

---

## 02 — L'architecture de Docker

### L'architecture client-serveur

- **Le client** : la commande `docker`. Elle ne fait rien elle-même, elle envoie des requêtes à l'API du démon.
- **Le démon et ses runtimes** : `dockerd` construit, télécharge et gère ; `containerd` et `runc` créent concrètement les conteneurs.
- **Le registre** : un serveur qui stocke et distribue les images. Docker Hub est le registre public par défaut.

### Image et conteneur

- **Image = le modèle.** Un paquet figé, en lecture seule : système de fichiers et métadonnées (commande de démarrage, ports, variables). Comparable à une **classe**.
- **Conteneur = l'instance.** Une image en cours d'exécution, avec sa propre couche d'écriture. Comparable à un **objet** : une image, plusieurs conteneurs.
- **Éphémère par nature.** Supprimer un conteneur supprime ses modifications. Ce qui doit durer va dans un volume.

### Une image est faite de couches

- **Une couche par instruction.** Chaque instruction du Dockerfile qui modifie les fichiers produit une couche, identifiée par une empreinte.
- **Partagées et réutilisées.** Dix images basées sur `python:3.12-slim` ne stockent cette base qu'une seule fois sur le disque.
- **Un cache de construction.** Si une couche n'a pas changé, `docker build` la réutilise : les reconstructions sont rapides.
- **Copie à l'écriture (copy-on-write).** Le conteneur écrit dans sa seule couche du dessus ; l'image reste intacte.

### Nommer une image : registre, dépôt, tag

| Nom écrit | Ce que Docker comprend |
|---|---|
| `nginx` | `docker.io/library/nginx:latest` — image officielle, tag `latest` par défaut |
| `python:3.12-slim` | Image officielle `python`, variante allégée de la version 3.12 |
| `imanec/roombook-api:1.2.0` | Image d'un compte personnel sur Docker Hub |
| `ghcr.io/equipe3/api:main` | Image hébergée sur le registre de GitHub |

Attention : `latest` est un simple tag par défaut, pas forcément la version la plus récente. En production, on fixe toujours un tag précis.

### Le cycle de vie d'un conteneur

Un conteneur s'arrête dès que son processus principal se termine. Un conteneur arrêté existe toujours : il apparaît dans `docker ps -a` jusqu'à sa suppression.

---
## 03 — Les commandes essentielles

### Installer et vérifier Docker

```bash
$ docker version
Client: … Server: …
$ docker info
$ docker run hello-world
Hello from Docker!
This message shows that your installation
appears to be working correctly.
```

- **Windows et macOS** : Docker Desktop — interface graphique, moteur Docker et Compose, dans une petite machine virtuelle Linux.
- **Linux** : Docker Engine, installé depuis les dépôts de Docker. Ajouter son utilisateur au groupe `docker` évite de taper `sudo`.
- **Licence** : Docker Desktop est gratuit pour l'enseignement, l'usage personnel et les petites entreprises ; payant pour les grandes.

### Gérer les images

| Commande | Rôle |
|---|---|
| `docker search nginx` | Chercher une image sur Docker Hub |
| `docker pull nginx:alpine` | Télécharger une image (et ses couches) |
| `docker images` | Lister les images locales (ou `docker image ls`) |
| `docker image inspect nginx:alpine` | Métadonnées complètes au format JSON |
| `docker history nginx:alpine` | Les couches de l'image et leur taille |
| `docker tag nginx:alpine monweb:v1` | Donner un nouveau nom à une image |
| `docker rmi monweb:v1` | Supprimer une image locale |

Privilégier les images officielles (badge « Docker Official Image ») et les variantes légères `-slim` ou `-alpine`.

### Lancer un conteneur : docker run

```bash
# Serveur web en arrière-plan
$ docker run -d --name web -p 8080:80 nginx:alpine
f3a9c2e81b4d…

# Shell interactif, supprimé à la sortie
$ docker run -it --rm ubuntu:24.04 bash
root@1c2d3e4f5a6b:/#

# Commande ponctuelle
$ docker run --rm alpine echo "Bonjour"
Bonjour
```

`docker run` est la commande centrale : elle télécharge l'image si besoin, crée le conteneur et le démarre.

Résultat : après la première commande, ouvrez <http://localhost:8080> : la page d'accueil de nginx s'affiche, servie par le conteneur.

### Les options de docker run à connaître

| Option | Effet |
|---|---|
| `-d` | Détaché : tourne en arrière-plan et rend la main |
| `-it` | Interactif avec un terminal (pour un shell) |
| `--name web` | Nommer le conteneur (sinon nom aléatoire) |
| `-p 8080:80` | Publier un port : port de l'hôte → port du conteneur |
| `-v donnees:/data` | Monter un volume ou un dossier (partie 05) |
| `-e CLE=valeur` | Définir une variable d'environnement |
| `--rm` | Supprimer le conteneur automatiquement à l'arrêt |
| `--restart unless-stopped` | Redémarrer automatiquement après une panne ou un reboot |

### Observer et entrer dans un conteneur

| Commande | Rôle |
|---|---|
| `docker ps` | Conteneurs en cours ; `-a` pour inclure les arrêtés |
| `docker logs -f web` | Afficher et suivre la sortie du conteneur |
| `docker exec -it web sh` | Ouvrir un shell dans un conteneur qui tourne |
| `docker inspect web` | Configuration complète : IP, montages, variables |
| `docker stats` | Consommation processeur et mémoire en temps réel |
| `docker top web` | Processus qui tournent dans le conteneur |
| `docker cp web:/etc/nginx/nginx.conf .` | Copier un fichier entre conteneur et hôte |

### Arrêter, supprimer, faire le ménage

```bash
$ docker stop web
$ docker start web
$ docker restart web
$ docker rm web
$ docker rm -f web

# Tout ce qui est inutilisé
$ docker system df
$ docker system prune
$ docker image prune -a
```

- **`stop`, puis `rm`.** `stop` envoie un signal d'arrêt propre ; `rm` supprime un conteneur arrêté. `rm -f` force les deux d'un coup.
- **Mesurer l'espace.** `docker system df` indique ce qu'occupent images, conteneurs, volumes et cache.
- **Faire le ménage.** `prune` supprime ce qui ne sert plus : conteneurs arrêtés, réseaux et images orphelines, cache.
- **Prudence.** `prune -a` et `prune --volumes` peuvent supprimer des images et des données encore utiles.

---

## 04 — Construire ses images : le Dockerfile

### Le Dockerfile : la recette d'une image

Exemple du cours (application Flask) :

```dockerfile
# Image de base officielle et légère
FROM python:3.12-slim
# Dossier de travail dans l'image
WORKDIR /app
# Dépendances d'abord : profite du cache
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# Puis le code de l'application
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

Le Dockerfile est la recette de l'image : un fichier texte, versionné avec le code, qui décrit pas à pas comment la construire.

- **Reproductible** : n'importe qui reconstruit exactement la même image à partir du dépôt.
- **Lisible et relu** : le Dockerfile passe en revue de code comme le reste, c'est de l'infrastructure as code.
- **Ordre des instructions** : ce qui change rarement en haut, ce qui change souvent en bas, pour profiter du cache.

### Les instructions principales

| Instruction | Rôle |
|---|---|
| `FROM` | Image de départ ; toujours la première instruction |
| `WORKDIR` | Dossier courant pour les instructions suivantes et au démarrage |
| `COPY` | Copier des fichiers du contexte de construction vers l'image |
| `RUN` | Exécuter une commande pendant la construction (installer des paquets) |
| `ENV` | Définir une variable d'environnement |
| `EXPOSE` | Documenter le port écouté (ne publie rien : c'est le rôle de `-p`) |
| `USER` | Utilisateur sous lequel tourne l'application |
| `CMD` | Commande lancée au démarrage du conteneur, remplaçable au `docker run` |
| `ENTRYPOINT` | Programme principal fixe ; `CMD` lui fournit alors des arguments par défaut |

### Construire l'image : docker build

```bash
$ docker build -t monapp:1.0 .
[+] Building 12.4s (10/10) FINISHED
=> [1/5] FROM python:3.12-slim
=> CACHED [3/5] COPY requirements.txt .
=> CACHED [4/5] RUN pip install …
=> [5/5] COPY . .
=> naming to docker.io/library/monapp:1.0

$ docker run -d -p 5000:5000 monapp:1.0
```

- **`-t nom:tag`** : nomme l'image dès sa construction.
- **Le point final** : c'est le contexte de construction, le dossier envoyé au démon. Le fichier `.dockerignore` en exclut `.git`, `node_modules`, `.env`…
- **`CACHED`** : ces étapes n'ont pas changé, leur couche est réutilisée. Seul le code modifié est recopié.

### Bonnes pratiques pour les images

- **Une image de base légère** : variantes `-slim` ou `-alpine`, moins de taille, moins de failles potentielles.
- **Des tags précis** : `python:3.12-slim` plutôt que `python:latest`, la construction reste reproductible.
- **Un `.dockerignore`** : exclure `.git`, les dépendances locales et surtout les fichiers de secrets.
- **Moins de couches inutiles** : regrouper les commandes liées dans un même `RUN` et nettoyer les caches dans la foulée.
- **Un utilisateur non root** : l'instruction `USER` limite les dégâts si l'application est compromise.
- **La construction en plusieurs étapes** : multi-stage build, compiler dans une image, ne livrer que le résultat dans une image minimale.
- **Jamais de secret dans une image** : toute personne qui la récupère peut lire toutes ses couches.

---
## 05 — Données, réseaux et Docker Compose

### Persister les données : volumes et montages

Un conteneur est éphémère : supprimer un conteneur supprime ses modifications. Ce qui doit durer va dans un volume.

| Mécanisme | Usage |
|---|---|
| **Bind mount** | Idéal en développement : on modifie le code sur l'hôte, le conteneur le voit aussitôt. |
| **Volume nommé** | Le choix pour les données durables (bases de données) : survit à la suppression du conteneur. `docker volume ls` / `create` / `rm`. |
| **tmpfs** | Pour des fichiers temporaires ou sensibles qui ne doivent jamais toucher le disque. |

### Faire communiquer les conteneurs : les réseaux

| Pilote | Usage |
|---|---|
| `bridge` | Par défaut : réseau privé sur l'hôte |
| `host` | Partage directement le réseau de l'hôte |
| `none` | Aucun réseau |

```bash
$ docker network create roombook-net
$ docker run -d --name db --network roombook-net …
$ docker run -d --name api --network roombook-net …
```

Sur un réseau créé par l'utilisateur, Docker fournit un DNS interne : les conteneurs se trouvent par leur nom.

### Plusieurs conteneurs : Docker Compose

Exemple du cours (application RoomBook, `compose.yaml`) :

```yaml
services:
  api:
    build: .
    ports: ["5000:5000"]
    environment:
      DB_HOST: db
    depends_on: [db]
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes: [pgdata:/var/lib/postgresql/data]
volumes:
  pgdata:
```

Docker Compose décrit une application multi-conteneurs dans un seul fichier : services, réseaux et volumes.

| Commande | Effet |
|---|---|
| `docker compose up -d` | Tout construire et démarrer |
| `docker compose ps` | État des services |
| `docker compose logs -f` | Journaux de tous les services |
| `docker compose down` | Tout arrêter et supprimer |

---

## 06 — Partager ses images sur Docker Hub

### Partager une image sur Docker Hub

```bash
# 1. S'authentifier ; utiliser un jeton d'accès personnel plutôt que le mot de passe.
$ docker login

# 2. Préfixer l'image par son identifiant Docker Hub.
$ docker tag monapp:1.0 imanec/monapp:1.0

# 3. Envoyer les couches ; celles déjà présentes ne sont pas renvoyées.
$ docker push imanec/monapp:1.0

# 4. Sur une autre machine : récupérer puis lancer avec docker run.
$ docker pull imanec/monapp:1.0
```

### Docker Hub : limites et bonnes pratiques

| Utilisateur | Limite de téléchargement (pull) |
|---|---|
| Sans authentification | 100 téléchargements par 6 heures, par adresse IP |
| Compte gratuit (Personal) connecté | 200 téléchargements par 6 heures |
| Abonnements payants | Pas de limite de débit (usage raisonnable) |

- **En salle de TP** : toute la salle sort souvent par la même adresse IP. Sans connexion, la limite commune est vite atteinte. Chaque étudiant fait `docker login`.
- **Public ou privé** : un dépôt public est visible et téléchargeable par tous ; les dépôts privés sont limités sur l'offre gratuite.
- **Autres registres** : GitHub Container Registry, GitLab, Azure Container Registry — même principe, mêmes commandes.

### Docker dans la chaîne DevOps

- **Construire une fois** : l'image produite par la CI est l'artefact unique. Celle qui est testée est celle qui part en production.
- **Déployer partout** : le même conteneur tourne en recette et en production ; seules les variables d'environnement changent.
- **Orchestrer ensuite** : pour des dizaines de conteneurs sur plusieurs machines, Kubernetes, prochaine étape du module.

---

## À retenir

1. Un conteneur est un processus isolé qui embarque l'application et ses dépendances ; il partage le noyau de l'hôte.
2. Une image est un modèle en couches, en lecture seule ; un conteneur en est une instance.
3. `docker run`, `ps`, `logs`, `exec`, `stop`, `rm` : le quotidien du conteneur.
4. Le Dockerfile décrit l'image ; `docker build` la construit en profitant du cache.
5. Volumes pour les données, réseaux pour la communication, Compose pour l'ensemble.
6. `docker login`, `tag`, `push` : l'image est partagée sur Docker Hub.

---

*Source : « Docker — Conteneurisation », Imane Chlioui. Support de cours uniquement, sans exercice.*
