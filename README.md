# TP-LB

Ce dépôt présente trois exemples de **load balancing** avec Docker et Nginx.
Chaque exercice utilise deux niveaux : des serveurs applicatifs en arrière-plan
et un serveur Nginx qui répartit les requêtes.

## Prérequis

- Docker
- Docker Compose (plugin `docker compose`)
- Git

Vérifiez que Docker fonctionne :

```bash
docker --version
docker compose version
docker info
```

## Structure du projet

```text
TP-LB/
├── tp-A/       Load balancing pondéré avec trois conteneurs Nginx
├── tp-B/       Deux applications Flask derrière un reverse proxy Nginx
└── tp-C/       Application Flask scalable avec Docker Compose
```

## TP-A : load balancing pondéré

Le scénario lance deux serveurs Nginx contenant chacun une page HTML, puis un
troisième Nginx faisant office de répartiteur. La configuration utilise
`weight=3` pour le premier serveur et `weight=1` pour le second.

Accès :

- Répartiteur : <http://localhost:83>
- Serveur 1 : <http://localhost:81>
- Serveur 2 : <http://localhost:82>

Démarrage :

```bash
cd tp-A
sh start.sh
```

Arrêt :

```bash
cd tp-A
sh stop.sh
```

Chaque page répond à un port différent, tandis que le port `83` doit alterner
les réponses en privilégiant le serveur 1.

## TP-B : deux applications Flask

Docker Compose construit deux applications Flask distinctes et les expose
derrière Nginx.

Accès :

- Via le load balancer : <http://localhost:8080>
- Application 1 : <http://localhost:5001>
- Application 2 : <http://localhost:5002>

Démarrage :

```bash
cd tp-B
docker compose up --build -d
```

Vérification :

```bash
curl http://localhost:8080
curl http://localhost:5001
curl http://localhost:5002
```

Arrêt :

```bash
docker compose down
```

## TP-C : montée en charge avec Docker Compose

Dans ce scénario, une seule application est définie dans Compose. Nginx la
joint via le nom de service `app`. Docker Compose permet ensuite de créer
plusieurs instances de ce service.

Démarrage avec une instance :

```bash
cd tp-C
docker compose up --build -d
```

Ouvrez <http://localhost:8080>.

Démarrage avec trois instances :

```bash
docker compose up --build -d --scale app=3
```

Chaque instance retourne son propre hostname Docker. Actualisez plusieurs fois
<http://localhost:8080> pour observer la répartition entre les instances.

Inspection et arrêt :

```bash
docker compose ps
docker compose logs nginx
docker compose down
```

## Commandes Docker utiles

Afficher les conteneurs actifs :

```bash
docker ps
```

Afficher les logs d'un service :

```bash
docker compose logs -f
```

Reconstruire les images et supprimer les conteneurs à l'arrêt :

```bash
docker compose up --build -d
docker compose down
```

## Dépannage

### Le port est déjà utilisé

Identifiez le processus ou le conteneur qui utilise le port concerné, puis
arrêtez-le. Vous pouvez notamment utiliser :

```bash
docker ps
docker compose down
```

### `docker compose` n'est pas reconnu

Installez le plugin Compose V2 fourni avec Docker Desktop ou Docker Engine.
Sur les anciennes installations, la commande équivalente peut être
`docker-compose`.
