# Cours 3b : les conteneurs et Docker

## 1. Le problème de départ
Tu as deux applications sur le même serveur. L'une veut Java 17, l'autre Java 21, et leurs bibliothèques se gênent. Et il y a la phrase célèbre : « **chez moi, ça marche !** », mais pas sur le serveur.

**La solution :** mettre chaque application dans une **boîte** avec tout ce qu'il lui faut (code, bibliothèques, configuration). Cette boîte est un **conteneur**.

👉 Pense aux conteneurs des bateaux : même forme partout, peu importe ce qu'il y a dedans.

## 2. VM ou conteneur ? ⭐⭐
- **VM** = une **maison** : elle a ses propres murs, son eau, son électricité (un OS complet).
- **Conteneur** = une **chambre d'hôtel** : chacun a sa clé, mais tous partagent l'eau et l'électricité du bâtiment (le **noyau** du host, le cœur du système).

| | VM | Conteneur |
|---|---|---|
| **Système** | Un OS complet par VM | **Partage le noyau** du host |
| **Isolation** | **Forte** (niveau matériel) | Plus faible (niveau OS) |
| **Taille** | Des Go | Des Mo |
| **Démarrage** | Secondes à minutes | Millisecondes à secondes |
| **Vitesse** | Petite perte (hyperviseur) | Presque native |
| **Plusieurs OS ?** | Oui, Windows + Linux | Non, même famille de noyau |
| **Usage** | Vieilles applications, OS différents | Microservices, CI/CD (tests et livraison automatiques) |

- ✅ Léger, rapide, **portable** (la même image marche du PC au serveur), facile à multiplier.
- ❌ Une faille du **noyau** touche tous les conteneurs.
- ❌ Les données sont **perdues** quand on supprime le conteneur, sauf si on les garde dehors.
- ❌ Beaucoup de conteneurs = besoin d'un orchestrateur.

⚠️ **Piège :** un conteneur Linux a besoin d'un noyau Linux. Sur Windows ou macOS, Docker utilise donc une **petite VM Linux** cachée.

## 3. Comment ça marche dans Linux ? ⭐⭐
Un conteneur n'est pas une machine. C'est un **processus** (un programme qui tourne) **isolé** par le noyau Linux, grâce à 2 mécanismes :

| Mécanisme | Question | Image de l'hôtel |
|---|---|---|
| **Namespaces** | Que peut-il **voir** ? | Les murs de la chambre |
| **cgroups** | Combien peut-il **utiliser** ? | Le compteur limité d'eau et d'électricité |

**Les 6 namespaces du cours :**

| Namespace | Il isole |
|---|---|
| **PID** | Les processus |
| **NET** | Le réseau |
| **MNT** | Les fichiers (points de montage) |
| **USER** | Les utilisateurs et groupes |
| **IPC** | La communication entre processus |
| **UTS** | Le nom de la machine |

**Exemple du PID** (le numéro d'un processus) : nginx porte le numéro **1850** vu du host, mais **12** vu du conteneur. C'est le **même** processus. Le host voit tout, le conteneur ne voit que lui-même.

**Les cgroups** limitent le CPU, la mémoire, le disque, le réseau et le nombre de processus. Ainsi, un conteneur ne peut pas épuiser tout le serveur.

## 4. L'histoire en une ligne
chroot (1979) → FreeBSD Jails (2000) → OpenVZ / cgroups (2005–2007) → **LXC** (2008) → **Docker** (2013) → standards **OCI** (2015).

- **LXC** = conteneur **système** : il ressemble à un petit Linux complet, avec plusieurs processus.
- **Docker** = conteneur **d'application** : en général, un conteneur pour une application.
- **OCI** = la norme commune. Une image faite avec Docker marche aussi avec d'autres outils.

⚠️ **Piège :** Docker n'a **pas inventé** les conteneurs. Il les a rendus **faciles** à construire, partager et lancer.

## 5. Docker : qui fait quoi ? ⭐
Docker suit le modèle **client-serveur**, comme un restaurant :

| Élément | Rôle | Image |
|---|---|---|
| **Client (CLI)** | Tu tapes `docker run` | Le client qui commande |
| **API REST** | Transporte la demande | Le serveur de salle |
| **dockerd** (daemon) | Programme de fond qui gère images et conteneurs | Le chef |
| **Registry** (Docker Hub) | Magasin d'images | Le fournisseur |

**Que se passe-t-il quand je tape `docker run nginx` ?**
```
1. CLI         → envoie la demande à l'API
2. dockerd     → l'image nginx est-elle déjà là ?
3. Registry    → sinon, on la télécharge (pull)
4. containerd  → gère la vie du conteneur
5. runc        → prépare namespaces + cgroups, puis démarre le processus
```

👉 **À apprendre :** dockerd **décide**, containerd **gère**, runc **crée**.

### Les alternatives

| Outil | Son point fort |
|---|---|
| **Podman** | **Sans daemon**, et sans droits administrateur par défaut (**rootless**), donc plus sûr |
| **containerd + nerdctl** | Le moteur utilisé dans Docker et par Kubernetes |
| **CRI-O** | Fait **seulement** pour Kubernetes (OpenShift) |
| **LXC / Incus** | Conteneurs **système**, comme de petites VM |

## 6. Image ou conteneur ? ⭐⭐
- **Image** = la **recette** : un modèle en **lecture seule**.
- **Conteneur** = le **gâteau** : une copie qui vit, faite à partir de la recette.

👉 En Java : l'image est la **classe**, le conteneur est l'**objet**. Une image peut donner 100 conteneurs.

**L'image est faite de couches (layers) empilées :**
```
┌───────────────────────────┐
│ Couche du conteneur       │ ← écriture possible, supprimée avec lui
├───────────────────────────┤
│ Ton application           │ ┐
│ Dépendances               │ │ image : lecture seule,
│ Runtime (Java, Python)    │ │ partagée entre conteneurs
│ Fichiers de base de l'OS  │ ┘
└───────────────────────────┘
```
Si tu changes ton code, Docker refait seulement la couche modifiée **et celles au-dessus**. C'est donc rapide.

⚠️ **Piège :** « fichiers de base de l'OS » ne veut pas dire « OS complet ». Il n'y a **pas de noyau** dans l'image.

## 7. La vie d'un conteneur

| Commande | Effet |
|---|---|
| `docker create` | Crée sans démarrer |
| `docker start` | Démarre |
| `docker run` | **create + start** |
| `docker pause` / `unpause` | Gèle / reprend |
| `docker stop` | Arrête, **garde** les données |
| `docker rm` | Supprime, **avec** ses données |
| `docker ps` | Liste ceux qui tournent (`-a` = tous) |
| `docker logs` | Affiche les messages |
| `docker exec -it nom sh` | Ouvre un terminal dedans |

⚠️ **Piège :** `stop` garde la couche d'écriture, `rm` la supprime. Pour garder des données (une base, par exemple), on utilise un **volume** : un dossier stocké **hors** du conteneur.

## 8. Le Dockerfile ⭐
C'est le fichier texte qui décrit **comment construire l'image** :
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt
EXPOSE 8000
CMD ["python", "app.py"]
```

| Instruction | Rôle |
|---|---|
| `FROM` | L'image de départ |
| `WORKDIR` | Le dossier de travail |
| `COPY` | Copie tes fichiers |
| `RUN` | Exécute une commande **pendant la construction** |
| `EXPOSE` | Indique le port utilisé |
| `CMD` | La commande lancée **au démarrage** du conteneur |

**Le parcours complet :** Dockerfile → `docker build` → **image** → `docker push` → registry → `docker pull` → `docker run` → **conteneur**.

⚠️ **Pièges :**
- `RUN` = à la construction, `CMD` = au démarrage.
- `EXPOSE` **informe** seulement. Pour ouvrir vraiment le port sur ta machine : `docker run -p 8000:8000`.

**Pour ton projet Spring Boot**, ce serait par exemple :
```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/app.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

## 9. L'orchestration ⭐
Avec 3 conteneurs, tu gères à la main. Avec 500 sur 20 serveurs, il faut un **chef d'orchestre**.

**L'idée centrale : l'état désiré.** Tu dis « je veux **3 copies** du site ». L'orchestrateur vérifie sans arrêt. Un serveur tombe ? Il relance la copie perdue ailleurs.

| Fonction | Idée simple |
|---|---|
| **Scheduling** | Choisir le meilleur serveur (**nœud**) |
| **Self-healing** | Remplacer ce qui tombe |
| **Scaling** | Ajouter ou enlever des copies |
| **Rolling update** | Changer de version petit à petit, **sans coupure** |

| Solution | Pour qui ? |
|---|---|
| **Kubernetes** | Le standard, très puissant mais complexe |
| **Docker Swarm** | Simple : petits groupes de serveurs, apprentissage |
| **Nomad** | Mélange de conteneurs, VM et programmes |
| **Kubernetes managé** (EKS, AKS, GKE) | Le fournisseur cloud gère Kubernetes pour toi |

> 💡 **Phrase pour l'examen**
> « Les namespaces limitent ce qu'un processus peut **voir**, les cgroups limitent ce qu'il peut **utiliser**. Ensemble, ils isolent le conteneur, qui partage le noyau du host. »

## 📝 À retenir
1. Conteneur = processus isolé qui **partage le noyau** : plus léger qu'une VM, mais moins isolé.
2. **Namespaces** = voir, **cgroups** = utiliser.
3. dockerd **décide**, containerd **gère**, runc **crée**.
4. **Image** = lecture seule. **Conteneur** = image + une couche d'écriture.
5. **Kubernetes** maintient l'**état désiré**.

## 🧠 Petit test
1. Un conteneur consomme toute la RAM du serveur. Quel mécanisme fallait-il utiliser : namespaces ou cgroups ?
2. Tu lances une base MySQL dans un conteneur, puis tu fais `docker rm`. Que deviennent les données ? Comment l'éviter ?
3. Une entreprise doit faire tourner Windows Server et Linux sur la même machine. VM ou conteneurs ?

### Réponses
1. Les **cgroups** : ils limitent la quantité de ressources. Les namespaces limitent seulement ce qu'il voit.
2. Elles sont **perdues**, car la couche d'écriture est supprimée avec le conteneur. Il faut un **volume**.
3. Des **VM** : chacune a son propre OS. Les conteneurs partagent le noyau du host, donc une seule famille de système.

---
[← Cours précédent](03_Virtualisation_des_serveurs_Ch2.md) · [Sommaire](../README.md) · [Cours suivant →](03c_Infrastructure_virtualisee_Ch4.md)
