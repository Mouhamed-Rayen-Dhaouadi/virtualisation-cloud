# Cours 2 : les autres formes de virtualisation

**L'idée est toujours la même :** séparer ce que l'utilisateur **voit** du matériel qui est **derrière**.

## 1. Le bureau (desktop)
**Problème :** une entreprise a 500 PC à installer, réparer et protéger un par un.

**Solution :** le bureau (Windows, applications, données) tourne dans un **data center** (salle de serveurs). Ton PC affiche seulement l'image, un peu comme Netflix, et envoie tes clics. Le transport se fait par un **protocole d'affichage**, comme **RDP**.

| Modèle | Idée simple |
|---|---|
| **VDI persistant** | Chacun a **sa** VM et garde ses réglages. Coûteux |
| **VDI non persistant** | Une VM neuve à chaque connexion, copiée d'une image modèle (**golden image**) |
| **RDSH (sessions)** | Plusieurs utilisateurs sur **un seul** Windows Server. Le moins cher, mais le moins isolé |
| **DaaS** | Le bureau est loué dans le cloud, par abonnement |
| **Côté client** | Le bureau tourne sur ton PC. Le seul qui marche **hors ligne** |

- ✅ Gestion centralisée, données protégées, télétravail facile.
- ❌ Dépend du réseau. **Boot storm** : tout le monde se connecte à 8 h et le système ralentit.

## 2. Les applications
**Problème :** deux applications demandent deux versions différentes du même fichier (DLL), donc il y a conflit.

**Solution :** mettre chaque application dans une **bulle** avec ses fichiers. Elle fonctionne **sans être installée** dans Windows. Pour la supprimer, on supprime son paquet. Exemples : App-V, MSIX.

⚠️ **Piège : bulle ou conteneur ?**
- **Bulle** : partage **tout le système** (noyau + bibliothèques). Surtout pour les applications de bureau.
- **Conteneur** (Docker) : partage **seulement le noyau** et apporte ses bibliothèques. Surtout pour les serveurs.

## 3. Le réseau
**But :** créer plusieurs réseaux **logiques** isolés sur les mêmes câbles et équipements.

| Technique | Idée simple |
|---|---|
| **VLAN** | Découpe un réseau local : étudiants, profs, téléphones. **4094** maximum |
| **VPN** | Tunnel **chiffré** (illisible pour les autres) à travers Internet |
| **VXLAN** | Comme un VLAN, mais pour le cloud : environ **16 millions** de réseaux |
| **SDN** | Un logiciel central (**contrôleur**) décide du chemin, les équipements obéissent |
| **NFV** | Le pare-feu ou le routeur devient un **logiciel**, sans boîtier spécial |

**VXLAN, comme une lettre :** on met le message dans une enveloppe, on l'envoie par le réseau normal, puis on l'ouvre à l'arrivée. Le **VTEP** ferme et ouvre l'enveloppe. Le **VNI** est le numéro du réseau virtuel.

⚠️ **Piège : SDN ou NFV ?** SDN **dirige** le trafic. NFV **fournit les fonctions** (pare-feu, routeur). Ils se complètent.

## 4. Le stockage
### D'abord, les 3 architectures ⭐

| | DAS | NAS | SAN |
|---|---|---|---|
| **Idée** | Disque branché à **un** serveur | Serveur de **fichiers** partagé | Réseau **spécial** pour le stockage |
| **Accès** | Bloc | **Fichier** | Bloc |
| **Coût** | Faible | Moyen | Élevé |
| **Usage** | Petit serveur | Dossiers partagés | Data center, bases de données |

💡 **Bloc** = le serveur voit un disque brut. **Fichier** = il voit des dossiers et des fichiers.

### Ensuite, la virtualisation
On réunit plusieurs baies de disques dans un seul **pool** (réserve commune), puis on y découpe des **volumes virtuels**. Une **table de correspondance** indique où se trouve chaque donnée.

- **Thin provisioning** : on promet 100 Go, mais on n'occupe que l'espace réellement écrit.
- **Tiering** : données très utilisées sur SSD, les autres sur disque moins cher.
- **Déduplication** : une donnée identique est stockée une seule fois.
- **Snapshot** : photo du disque à un instant. ⚠️ **Ce n'est pas une sauvegarde**, car il dépend du disque d'origine.

**Formes modernes :**
- **SDS** : le stockage est géré par logiciel sur des serveurs ordinaires.
- **HCI** : calcul et stockage sont réunis dans les mêmes serveurs.
- **Objet** : fichiers accessibles par une clé, comme Amazon S3.

> 💡 **Phrase pour l'examen**
> « Le NAS partage des **fichiers** sur le réseau local, alors que le SAN fournit un accès par **blocs** sur un réseau dédié. »

## 📝 À retenir
1. **Bureau** : il tourne au data center, ton PC l'affiche (sauf côté client).
2. **Application** : une bulle isolée, sans installation.
3. **Réseau** : VLAN = 4094, VXLAN = 16 millions, SDN dirige, NFV fournit les fonctions.
4. **Stockage** : DAS = un serveur, NAS = fichiers, SAN = blocs partagés.

## 🧠 Petit test
1. Un centre d'appels veut la solution de bureau la moins chère. Laquelle choisis-tu ?
2. Pourquoi un fournisseur cloud préfère-t-il VXLAN à VLAN ?
3. Quelle est la différence entre NAS et SAN ?

### Réponses
1. **RDSH** : plusieurs utilisateurs partagent un seul Windows Server.
2. VXLAN permet environ **16 millions de réseaux**, contre 4094 pour VLAN. En plus, il passe par-dessus le réseau IP du data center.
3. Le **NAS** partage des **fichiers** sur le réseau local. Le **SAN** donne accès à des **blocs** (un disque brut) sur un réseau dédié.

---
[← Cours précédent](01_Virtualisation_les_bases_Ch1.md) · [Sommaire](../README.md) · [Cours suivant →](03_Virtualisation_des_serveurs_Ch2.md)
