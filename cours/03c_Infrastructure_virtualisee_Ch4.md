# Cours 3c : l'infrastructure virtualisée complète

## 1. L'idée
Tu connais déjà 4 briques : les **VM**, les **conteneurs**, le **réseau virtuel** et le **stockage virtuel**. Ce cours montre comment elles travaillent **ensemble**.

👉 Avoir des briques, du ciment et des tuyaux, ce n'est pas encore avoir une maison. Ici, on construit la maison.

## 2. Les 5 couches ⭐⭐

| Couche | Rôle | Exemples |
|---|---|---|
| **5. Gestion et orchestration** | Le cerveau : place, surveille, répare | vCenter, Proxmox VE, Kubernetes |
| **4. Calcul (compute)** | Fait tourner VM et conteneurs | KVM, ESXi, Docker |
| **3. Réseau** | Relie et sépare | Open vSwitch, VXLAN, SDN |
| **2. Stockage** | Garde les données | VMDK, QCOW2, Ceph, vSAN |
| **1. Matériel** | Serveurs, câbles, disques | Serveurs x86, SSD |

👉 Chaque couche **s'appuie sur celle du dessous** et **sert celle du dessus**. Si on enlève une couche, tout s'effondre.

💡 **vSwitch** = commutateur virtuel : il relie les cartes réseau virtuelles (**vNIC**) des VM au vrai réseau. **VMDK, QCOW2** = formats de fichiers de disque virtuel.

## 3. Créer une VM : le voyage complet ⭐⭐
C'est comme réserver une chambre d'hôtel :

| Étape | Ce qui se passe | Image |
|---|---|---|
| **1. Demande** | Tu choisis un modèle : 2 vCPU, 4 Go de RAM, 50 Go | Tu réserves |
| **2. Placement** | La gestion choisit le serveur qui a assez de place | La réception choisit la chambre |
| **3. Calcul** | L'hyperviseur démarre la VM | On ouvre la chambre |
| **4. Stockage** | Un disque virtuel est attaché | On met l'armoire |
| **5. Réseau** | Port sur le vSwitch, adresse IP (par **DHCP**), règles de sécurité | On branche le téléphone |
| **6. Prête** | L'OS démarre, la surveillance commence | Tu entres |

**Durée typique :** 5 à 30 secondes pour une VM, quelques secondes pour un conteneur.

## 4. Le pool : 3 serveurs deviennent un seul ⭐
Serveurs A (32 vCPU), B (64) et C (16) → un pool de **112 vCPU**. Tu ne choisis plus un serveur, tu prends dans la réserve.

**Ce que le pool permet :**
- **Over-commitment (surréservation)** : promettre plus que ce qu'on a. Comme une compagnie aérienne qui vend 105 billets pour 100 places. Valeurs typiques : **4:1** pour le CPU, **1,5:1** pour la RAM.
- **DRS** : déplace les VM automatiquement pour équilibrer la charge.
- **Haute disponibilité (HA)** : redémarre les VM ailleurs après une panne.
- **Consolidation** : moins de serveurs, moins d'électricité.

**VM et conteneurs ensemble ?** Oui, ils se complètent :
- **VM** : isolation forte, vieilles applications, bases de données.
- **Conteneurs** : microservices modernes, rapides et nombreux.

## 5. Les 7 composants d'une vraie production

| Composant | Idée simple |
|---|---|
| **1. Aide du matériel** | Le processeur aide l'hyperviseur |
| **2. Gestion des ressources** | Partager de façon juste |
| **3. Performance** | Presque la vitesse d'une vraie machine |
| **4. Réseau** | Séparé et doublé |
| **5. Stockage** | Partagé et solide |
| **6. Sauvegarde** | Survivre aux catastrophes |
| **7. Plateforme de gestion** | Un seul tableau de bord |

### 5.1 L'aide du matériel

| Technologie | Elle aide |
|---|---|
| **VT-x / AMD-V** | Le **processeur** (cours 3) |
| **EPT / NPT** | La **mémoire** |
| **IOMMU, SR-IOV** | Les **cartes** réseau et disque : accès direct et sûr |
| **vGPU** | La **carte graphique**, partagée entre VM (IA, bureaux virtuels) |

### 5.2 Partager les ressources ⭐

| Réglage | Idée | Image du gâteau |
|---|---|---|
| **Reservation** | Minimum **garanti** | « Tu auras au moins 2 parts » |
| **Limit** | Maximum **interdit à dépasser** | « Jamais plus de 4 parts » |
| **Shares** | **Priorité** s'il n'y en a pas assez | « Les enfants d'abord » |

💡 **Ballooning** : le host récupère la mémoire que les VM n'utilisent pas.

⚠️ Trop d'over-commitment = **contention** : les VM se battent pour les ressources et **tout le monde ralentit**.

### 5.3 La performance (pour les VM exigeantes)
- **NUMA** : garder le processeur près de sa mémoire.
- **CPU pinning** : réserver des cœurs physiques à une VM.
- **Large pages** : des pages mémoire plus grandes, donc moins de travail de gestion.
- **Pilotes paravirtualisés** (virtio) : ils parlent directement à l'hyperviseur.
- **DPDK, SmartNIC** : traiter le réseau plus vite, ou en décharger le processeur principal.

### 5.4 Le réseau
**4 trafics à séparer :** gestion, applications, migration, stockage. Sinon, une grosse migration ralentit les utilisateurs.

On **double** aussi les cartes et les commutateurs, pour éviter le point unique de panne. Un **commutateur distribué** garde les mêmes règles sur tous les serveurs.

### 5.5 Le stockage : 3-tier ou HCI ? ⭐

| | 3-tier (classique) | HCI (hyperconvergé) |
|---|---|---|
| **Principe** | Serveurs + réseau SAN + baie de disques, **séparés** | Calcul et stockage **dans le même serveur** |
| **Avantage** | On agrandit chacun séparément | Simple : on ajoute un nœud |
| **Limite** | Plus de matériel et de compétences | Calcul et stockage grandissent **ensemble** |
| **Exemples** | Baie SAN | vSAN, Ceph, Nutanix |

👉 Le **stockage partagé** (tous les serveurs voient les mêmes disques) est la base de la live migration et de la HA.

### 5.6 La sauvegarde ⭐⭐

| Mot | Question | Exemple |
|---|---|---|
| **RPO** | Combien de **données** puis-je perdre ? | Sauvegarde chaque nuit = jusqu'à 24 h perdues |
| **RTO** | Combien de **temps** puis-je être arrêté ? | Service rétabli en 2 h maximum |

```
Dernière bonne copie ───── Panne ───── Service rétabli
        └──── RPO ────────┘   └──── RTO ─────┘
```

- **Snapshot** : retour rapide avant un changement. **Pas une sauvegarde** (même stockage).
- **Sauvegarde image** : copie toute la VM sur un **autre** stockage.
- **Réplication** : copie à jour sur un **second site**.
- **Plan de reprise** : la liste écrite **et testée** des étapes après une catastrophe.

**Règle 3-2-1 :** **3** copies, sur **2** supports différents, dont **1** hors du site.

⚠️ **Piège :** la HA ne remplace pas la sauvegarde. Si tu supprimes un fichier par erreur, il est supprimé partout !

### 5.7 Les plateformes

| Plateforme | Hyperviseur | Outil de gestion | Pour qui ? |
|---|---|---|---|
| **VMware vSphere** | ESXi | vCenter | Grandes entreprises |
| **Microsoft** | Hyper-V | SCVMM | Entreprises Windows |
| **Proxmox VE** | KVM + LXC | Interface web intégrée | PME, écoles, open source |
| **Nutanix** | AHV | Prism | HCI |
| **oVirt / XCP-ng** | KVM / Xen | oVirt Engine / Xen Orchestra | Open source |

💡 Depuis le rachat de VMware par **Broadcom** (2023), les licences ont changé et beaucoup d'entreprises étudient d'autres solutions.

## 6. Résister aux pannes ⭐

| Couche | Panne | Solution |
|---|---|---|
| **Calcul** | Un serveur tombe | **HA** : les VM redémarrent ailleurs (30 à 60 s) |
| **Réseau** | Un câble ou un switch | Liens doublés, plusieurs chemins (**ECMP**) |
| **Stockage** | Un disque | **3 copies**, recréées automatiquement |
| **Gestion** | Le contrôleur | Un second prend le relais. Kubernetes : vote entre plusieurs (**Raft**) |

**Raft :** avec N contrôleurs, on supporte **(N − 1) / 2** pannes. Avec 3 → **1** panne. Avec 5 → **2** pannes.

**Objectif :** 99,99 %, soit moins de 53 minutes d'arrêt par an.

⚠️ **Piège : HA ou live migration ?**

| | HA | Live migration |
|---|---|---|
| **Quand ?** | **Après** une panne | **Avant** une maintenance prévue |
| **Coupure** | Oui, la VM **redémarre** | Presque rien (moins de 1 s) |

### La live migration en 5 étapes
1. **Réseau** : on copie la mémoire pendant que la VM tourne (**pre-copy**, cours 3).
2. **Calcul** : courte pause, on copie les dernières **dirty pages**.
3. **Stockage** : le disque **ne bouge pas**, seul l'accès change.
4. **Réseau** : on annonce la nouvelle position de la VM.
5. **Gestion** : on libère l'ancien serveur.

**Conditions :** stockage partagé, processeurs compatibles, réseau de migration dédié.

⚠️ Ce chapitre dit que le stockage partagé est **obligatoire**. Le chapitre 2 accepte aussi de **migrer le stockage avant**. À l'examen : « stockage partagé », puis cite l'autre cas si tu as le temps.

## 7. Isoler et protéger ⭐
**Exemple :** la Finance et la R&D sont sur les **mêmes serveurs**, mais avec des réseaux VXLAN différents, des espaces de stockage différents et des règles différentes. Elles ne se voient pas.

**Défense en profondeur** = plusieurs protections, comme un château : fossé, mur, porte, garde.

| Couche | Protections |
|---|---|
| **Calcul** | Isolation des VM, démarrage vérifié (Secure Boot), mémoire chiffrée |
| **Réseau** | **Micro-segmentation** : un pare-feu **par VM** |
| **Stockage** | Disques chiffrés, snapshots **immuables** (non modifiables) |
| **Gestion** | **RBAC** (droits selon le rôle), journal de toutes les actions |

💡 **Zero-trust** = ne faire confiance à personne par défaut, même à l'intérieur du réseau.

💡 **Trafic est-ouest** = entre machines du data center. **Nord-sud** = avec l'extérieur.

⚠️ **Piège :** VXLAN **sépare**, mais **ne chiffre pas**. Pour chiffrer : IPsec, MACsec ou WireGuard.

## 8. Surveiller toutes les couches

| Couche | À regarder |
|---|---|
| **Calcul** | **vCPU ready time** : temps où la VM **attend** un cœur |
| **Réseau** | Latence, débit, paquets perdus |
| **Stockage** | **IOPS** (opérations par seconde), latence |
| **Gestion** | Délais de placement, conteneurs qui redémarrent sans arrêt |

**Les 4 signaux d'or :** **latence, trafic, erreurs, saturation**.

👉 Une VM lente n'a pas toujours un problème de CPU : cherche aussi côté stockage et réseau.

> 💡 **Phrase pour l'examen**
> « La haute disponibilité protège contre une panne matérielle, mais pas contre une suppression, une corruption ou la perte du site : il faut donc aussi une sauvegarde. »

## 📝 À retenir
1. 5 couches : **matériel, stockage, réseau, calcul, gestion**.
2. La **gestion** est le cerveau : elle commande les autres couches.
3. **Reservation** = minimum, **limit** = maximum, **shares** = priorité.
4. **RPO** = données perdues, **RTO** = temps d'arrêt, règle **3-2-1**.
5. **HA** = redémarrer après une panne, **live migration** = déplacer sans coupure visible.

## 🧠 Petit test
1. Une entreprise sauvegarde ses VM toutes les 6 heures et met 1 heure à tout rétablir. Quel est son RPO ? Son RTO ?
2. Un serveur tombe en panne d'un coup. Les VM sont-elles sauvées par la live migration ou par la HA ?
3. Une VM de test prend tout le CPU et gêne les autres. Quel réglage utilises-tu : reservation, limit ou shares ?

### Réponses
1. **RPO = 6 h** (au pire, on perd 6 h de données). **RTO = 1 h**.
2. Par la **HA** : les VM redémarrent sur un autre serveur. La live migration a besoin que le serveur de départ fonctionne encore.
3. **Limit** : elle fixe un maximum. (Les shares aident aussi, mais seulement quand les ressources manquent.)

---
[← Cours précédent](03b_Conteneurs_et_Docker_Ch3.md) · [Sommaire](../README.md) · [Cours suivant →](04_Bases_du_cloud_Ch5.md)
