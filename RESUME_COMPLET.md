# Résumé complet : Virtualisation et cloud

Ce résumé **relie les 9 cours** (chapitres 1 à 8). Pour le détail et les exemples, ouvre le cours indiqué entre parenthèses.

## 1. La grande image : du serveur au cloud
Tout le module raconte une seule histoire : on part d'un **serveur mal utilisé** et on arrive à un **service loué en quelques clics**.

```
 5. GÉRER LE CLOUD      FCAPS, monitoring, disponibilité          (cours 7)
        ▲
 4. CLOUD               libre-service, élasticité, mesure         (cours 4)
        │                 QUOI louer ?  IaaS, PaaS, SaaS          (cours 5)
        │                 OÙ et POUR QUI ?  public, privé...      (cours 6)
        ▲
        │   + automatisation, portail, facturation
        │
 3. INFRASTRUCTURE      les 5 couches assemblées + HA, sauvegarde (cours 3c)
        ▲
 2. LES BRIQUES         VM et hyperviseurs                        (cours 1, 3)
        │               conteneurs, Docker, Kubernetes            (cours 3b)
        │               bureau, applications, réseau, stockage    (cours 2)
        ▲
 1. LE PROBLÈME         un serveur utilisé à 10 % seulement       (cours 1)
```

👉 **La phrase qui résume tout :** la virtualisation **partage** le matériel, l'orchestration **automatise**, et le cloud en fait un **service à la demande**.

## 2. Chaque cours en quelques lignes

### Cours 1 : les bases (Ch1)
- Virtualiser = **partager** une machine + **isoler** les systèmes. Utilisation : 10 % → 70–80 % (**consolidation**).
- **Host** = machine physique, **hyperviseur** = gérant, **VM** = faux ordinateur, **guest** = système installé dedans.
- 5 propriétés : compatibilité binaire, interposition, **isolation**, **encapsulation** (la VM = des fichiers), portabilité.
- **Popek & Goldberg** : équivalence, contrôle, efficacité.
- Limites : point unique de panne, VM sprawl (trop de VM oubliées).

### Cours 2 : les autres formes (Ch1)
- **Bureau** : VDI persistant (sa VM à soi), non persistant (VM neuve), **RDSH** (le moins cher), DaaS (loué).
- **Application** : dans une bulle, sans installation.
- **Réseau** : VLAN (**4094**), VXLAN (**16 millions**), SDN **dirige**, NFV **fournit les fonctions**.
- **Stockage** : DAS (un serveur), **NAS = fichiers**, **SAN = blocs**. Thin provisioning, tiering, déduplication.

### Cours 3 : les serveurs (Ch2)
- Problème : le noyau de la VM veut le **Ring 0**, et environ 17 instructions x86 ne donnaient pas d'alerte.
- 3 techniques : complète = **traduction binaire**, para = **hypercalls**, assistée = **processeur** (VT-x, AMD-V).
- **Type 1** (sur le matériel : ESXi, Hyper-V, KVM), **type 2** (sur un OS : VirtualBox).
- **Monolithique** (pilotes dedans : ESXi), **micro-noyau** (pilotes à part : Hyper-V).
- Migration : froide, tiède, **à chaud**. **Pre-copy** par défaut, **post-copy** si la mémoire change trop.

### Cours 3b : les conteneurs (Ch3)
- Conteneur = processus isolé qui **partage le noyau** du host. Léger et rapide, mais isolation plus faible.
- **Namespaces** = ce qu'il voit. **cgroups** = ce qu'il utilise.
- **LXC** = conteneur système, **Docker** = conteneur d'application, **OCI** = la norme.
- dockerd **décide**, containerd **gère**, runc **crée**.
- **Image** = couches en lecture seule. **Conteneur** = image + couche d'écriture.
- Dockerfile → build → image → run → conteneur.
- **Kubernetes** : scheduling, self-healing, scaling, rolling update.

### Cours 3c : l'infrastructure complète (Ch4)
- 5 couches : matériel, stockage, réseau, calcul, **gestion** (le cerveau).
- Créer une VM : demande → placement → calcul → stockage → réseau → prête.
- Pool, **over-commitment** (4:1 CPU, 1,5:1 RAM), DRS.
- **Reservation** = minimum, **limit** = maximum, **shares** = priorité.
- **3-tier** (tout séparé) ou **HCI** (calcul + stockage ensemble).
- **RPO** = données perdues, **RTO** = temps d'arrêt, règle **3-2-1**.
- **HA** = redémarre après une panne. **Live migration** = déplace avant une maintenance.
- Sécurité en couches, micro-segmentation, RBAC, zero-trust.

### Cours 4 : les bases du cloud (Ch5)
- Définition du **NIST** : accès réseau, à la demande, ressources partagées, vite obtenues et libérées.
- 5 caractéristiques : **libre-service, accès réseau, pooling, élasticité, mesure**.
- **Horizontal** = nombre de machines (out/in), **vertical** = taille (up/down).
- **Région** = zone géographique, contient au moins 3 **AZ** (data centers isolés).
- 5 acteurs : consumer, provider, **broker**, auditor, carrier.
- Broker : intermédiation = **améliore**, agrégation = **combine**, arbitrage = **choisit**.

### Cours 5 : les services (Ch6)
- **IaaS** = machines (EC2), **PaaS** = plateforme pour ton code (Heroku), **SaaS** = logiciel fini (Gmail).
- De IaaS vers SaaS : moins de contrôle, moins de travail, **plus de lock-in**.
- **FaaS** = une fonction payée à l'exécution (Lambda). Aussi NaaS et DaaS.
- **SLA** = contrat qui garantit un niveau de service.

### Cours 6 : les déploiements (Ch7)
- **Public** (tous), **privé** (une organisation), **communautaire** (un groupe), **hybride** (au moins 2 clouds).
- Privé = **réservé**. Il peut être externalisé, et n'est **pas automatiquement plus sûr**.
- Communautaire : la sécurité dépend du **membre le plus faible**.
- **Cloud bursting** = déborder vers le public pendant un pic.

### Cours 7 : la gestion (Ch8)
- **FCAPS** : Fault, Configuration, Accounting, Performance, Security.
- 4 défis : échelle, abstraction, fédération, dynamisme.
- Boucle : **collecter → analyser → alerter → agir**.
- **Disponibilité = MTBF / (MTBF + MTTR)**.
- Monitoring = **y a-t-il** un problème ? Observabilité = **pourquoi** ? (metrics, logs, traces)

## 3. Un exemple qui relie tout
Une boutique en ligne prépare les soldes :

1. Son application est dans des **conteneurs**, sa base de données dans une **VM** (cours 3b, 3c).
2. L'**hyperviseur** de type 1 fait tourner les VM, le **réseau virtuel** sépare le site de la base (cours 2, 3).
3. Son cloud **privé** suffit toute l'année (cours 6).
4. Le jour des soldes, le **monitoring** voit le CPU à 90 % (cours 7).
5. L'**auto-scaling** ajoute des machines : c'est l'**élasticité horizontale** (cours 4).
6. Le privé est plein, le surplus part vers le **IaaS** d'un cloud public : **cloud bursting**, donc cloud **hybride** (cours 5, 6).
7. Un serveur tombe : la **HA** redémarre ses VM ailleurs (cours 3c).
8. Après les soldes, elle libère les machines et paie seulement l'usage : **service mesuré** (cours 4).

## 4. Les tableaux à connaître

### VM ou conteneur ?

| | VM | Conteneur |
|---|---|---|
| **Noyau** | Le sien | Celui du host |
| **Isolation** | Forte | Plus faible |
| **Taille, démarrage** | Go, secondes à minutes | Mo, très rapide |
| **Choisir si** | OS différents, vieille application | Microservices, CI/CD |

### Qui gère quoi ?

| Couche | IaaS | PaaS | SaaS |
|---|---|---|---|
| Application, données | **Toi** | **Toi** | Fournisseur |
| Runtime, middleware, OS | **Toi** | Fournisseur | Fournisseur |
| Virtualisation, matériel | Fournisseur | Fournisseur | Fournisseur |

### Les 4 déploiements

| | Public | Privé | Communautaire | Hybride |
|---|---|---|---|---|
| **Pour qui ?** | Tous | Une organisation | Un groupe | Mélange |
| **Point fort** | Élastique, sans achat | Contrôle | Coûts partagés | Souple |
| **Point faible** | Peu de contrôle | Cher | Membre le plus faible | Complexe |

### Virtualisation ou cloud ?

| | Virtualisation seule | Cloud |
|---|---|---|
| **Libre-service** | ❌ | ✅ |
| **Élasticité** | Souvent à la main | Rapide, souvent automatique |
| **Mesure** | Pas toujours | ✅ |

## 5. Les calculs

**Disponibilité** = MTBF / (MTBF + MTTR). N'oublie pas les parenthèses !
- 990 h de marche, 10 h de réparation : 990 / 1000 = **99 %**.
- 998 h de marche, 2 h de réparation : 998 / 1000 = **99,8 %**.

**Arrêt par an** = (1 − disponibilité) × 8760 heures.
- 99,9 % : 0,001 × 8760 = **8,76 h**.
- 99,99 % : 0,0001 × 8760 = 0,876 h = **52,6 min**.

**Raft (contrôleurs Kubernetes)** : pannes supportées = (N − 1) / 2. Avec 3 → **1**, avec 5 → **2**.

**Over-commitment** : 32 cœurs avec un ratio 4:1 → **128 vCPU** à distribuer.

## 6. Les pièges classiques ⚠️

| On confond | La différence |
|---|---|
| **VM / guest** | La machine virtuelle / le système installé dedans |
| **Type 1-2 / monolithique-micro-noyau** | **Où** il tourne / **comment** il est construit |
| **Namespaces / cgroups** | Voir / utiliser |
| **Image / conteneur** | Lecture seule / vivant, avec une couche d'écriture |
| **`RUN` / `CMD`** | À la construction / au démarrage |
| **NAS / SAN** | Fichiers / blocs |
| **SDN / NFV** | Dirige / fournit les fonctions |
| **Snapshot / sauvegarde** | Même stockage / stockage séparé |
| **HA / live migration** | Après une panne / avant une maintenance |
| **RPO / RTO** | Données perdues / temps d'arrêt |
| **Région / AZ** | La zone géographique / les data centers isolés dedans |
| **Horizontal / vertical** | Nombre / taille |
| **PaaS / FaaS** | Application souvent allumée / fonction qui s'arrête |
| **Privé / sur site** | Réservé / dans mes locaux |
| **Monitoring / observabilité** | Y a-t-il un problème / pourquoi |
| **Traces / logs** | Le chemin d'une requête / le journal des événements |
| **Orchestrateur / hyperviseur** | Décide / crée la VM |

### Tes 4 points à revoir en priorité
Ce sont ceux qui t'ont fait hésiter dans les petits tests :
1. **Région et AZ** (cours 4).
2. **Le point faible du communautaire** : le membre le plus faible (cours 6).
3. **Le calcul de disponibilité** (cours 7).
4. **Traces et logs** (cours 7).

## 7. Que faut-il apprendre par cœur ?

| Niveau | Quoi |
|---|---|
| 🔴 **Par cœur** | Les 5 caractéristiques du NIST, les 5 acteurs, qui gère quoi (IaaS/PaaS/SaaS), type 1 / type 2, namespaces / cgroups, FCAPS, la formule de disponibilité, RPO / RTO |
| 🟠 **Comprendre** | Les 3 techniques x86, pre-copy / post-copy, VM ou conteneur, les 5 couches, les 4 déploiements, HA, le cloud bursting |
| 🟢 **Reconnaître** | Les noms d'outils (vCenter, Podman, Ceph, CloudWatch...), les dates, NUMA, SR-IOV, DPDK |

## 8. Questions probables d'examen (avec réponses courtes)
Ce sont **mes** propositions à partir du cours, pas de vrais sujets d'examen.

1. **Quels sont les 3 critères de Popek & Goldberg ?** Équivalence, contrôle des ressources, efficacité.
2. **Pourquoi l'émulation ne les respecte-t-elle pas tous ?** Elle traduit les instructions : pas d'efficacité.
3. **Pourquoi x86 était-il difficile à virtualiser ?** Environ 17 instructions sensibles ne déclenchaient pas d'alerte (trap).
4. **Différence entre type 1 et type 2 ?** Le type 1 tourne directement sur le matériel, le type 2 sur un système existant.
5. **Pre-copy ou post-copy ?** Pre-copy : on copie avant de basculer, plus sûr. Post-copy : on bascule tout de suite, chaque page est copiée une seule fois, plus risqué.
6. **Pourquoi VXLAN plutôt que VLAN dans le cloud ?** 16 millions de réseaux au lieu de 4094, et il passe par-dessus un réseau IP.
7. **Différence entre VM et conteneur ?** La VM a son OS complet et une isolation forte. Le conteneur partage le noyau du host : plus léger, mais moins isolé.
8. **À quoi servent les namespaces et les cgroups ?** Les namespaces limitent ce qu'un processus voit, les cgroups ce qu'il consomme.
9. **Que se passe-t-il avec `docker run` ?** Le CLI appelle dockerd, l'image est téléchargée si besoin, containerd gère le conteneur, runc le crée et le démarre.
10. **Différence entre image et conteneur ?** L'image est en lecture seule, le conteneur ajoute une couche d'écriture.
11. **Pourquoi un orchestrateur ?** Pour placer, réparer, multiplier et mettre à jour les conteneurs sur plusieurs serveurs.
12. **Citez les 5 couches d'une infrastructure virtualisée.** Matériel, stockage, réseau, calcul, gestion.
13. **La HA remplace-t-elle la sauvegarde ?** Non : elle protège d'une panne matérielle, pas d'une suppression ou d'une corruption.
14. **Différence entre RPO et RTO ?** RPO = données qu'on accepte de perdre, RTO = durée d'arrêt acceptée.
15. **Les 5 caractéristiques du cloud ?** Libre-service à la demande, accès réseau étendu, mise en commun, élasticité rapide, service mesuré.
16. **Un data center virtualisé est-il un cloud ?** Pas forcément : il manque le libre-service, l'élasticité automatique et la mesure.
17. **Qui met à jour l'OS en IaaS et en PaaS ?** Le client en IaaS, le fournisseur en PaaS.
18. **Qu'est-ce que le vendor lock-in ?** Être dépendant d'un fournisseur, car partir coûte cher. Risque le plus élevé en SaaS.
19. **Le cloud privé est-il toujours plus sûr ?** Non : plus de contrôle, mais l'organisation doit tout protéger elle-même.
20. **Qu'est-ce que le cloud bursting ?** Envoyer le surplus vers un cloud public pendant un pic.
21. **Que veut dire FCAPS ?** Fault, Configuration, Accounting, Performance, Security.
22. **Comment améliorer la disponibilité ?** Augmenter le MTBF (redondance) ou réduire le MTTR (alertes, automatisation).
23. **Quels sont les 3 piliers de l'observabilité ?** Metrics, logs, traces.

---
[Sommaire](README.md) · [Commencer par le cours 1 →](cours/01_Virtualisation_les_bases_Ch1.md)
