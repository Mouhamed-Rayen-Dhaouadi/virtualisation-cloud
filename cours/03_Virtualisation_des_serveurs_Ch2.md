# Cours 3 : la virtualisation des serveurs

## 1. Le problème : qui commande le processeur ?
Le processeur a des niveaux de droits, appelés **anneaux (rings)** :
- **Ring 0** : tous les droits. Réservé au **noyau**, le cœur du système.
- **Ring 3** : droits limités. Pour les **applications**.
- Les rings 1 et 2 ne sont presque pas utilisés.

**Le conflit :** le noyau de chaque VM veut le Ring 0, mais l'hyperviseur doit rester le seul maître.

**L'idée :** quand la VM lance une instruction sensible (qui touche au matériel), le processeur **alerte** l'hyperviseur, qui agit à sa place. Cette alerte s'appelle un **trap**.

⚠️ Sur les anciens processeurs x86 (ceux des PC), environ **17 instructions** ne déclenchaient **aucune alerte**. Il a donc fallu trouver 3 solutions.

## 2. Les 3 techniques ⭐
Imagine un locataire qui parle une autre langue que le gérant :

| | Complète | Paravirtualisation | Assistée par le matériel |
|---|---|---|---|
| **Image** | Un **traducteur** entre les deux | Le locataire **apprend la langue** du gérant | L'immeuble est **équipé** pour ça |
| **Mécanisme** | **Traduction binaire** | **Hypercalls** (appels directs à l'hyperviseur) | **Trap automatique** (VT-x, AMD-V) |
| **Guest modifié ?** | Non | **Oui** | Non |
| **Windows classique ?** | Oui | **Non** (code source fermé) | Oui |
| **Vitesse** | La plus lente | Meilleure | La meilleure |
| **Exemple** | Ancien VMware | Xen PV | Tous les hyperviseurs actuels |

- **Complète** : seules les instructions du noyau sont traduites. Celles des applications vont **directement** au processeur.
- **Assistée** : le processeur a deux modes, **root** (hyperviseur) et **non-root** (VM). La VM a ainsi son propre Ring 0, sans danger.

💡 **Virtualisation imbriquée (nested)** : un hyperviseur dans une VM, utile pour les tests et les formations.

## 3. Les hyperviseurs : 2 questions différentes ⭐
### Question 1 : OÙ tourne-t-il ?

| | Type 1 (bare-metal) | Type 2 (hosted) |
|---|---|---|
| **Position** | Directement sur le **matériel** | Sur un **système existant**, comme une application |
| **Vitesse** | Presque native | Plus faible |
| **Usage** | Data centers | Tests, études |
| **Exemples** | ESXi, Hyper-V, KVM, XenServer | VirtualBox, VMware Workstation |

⚠️ **Piège :** **KVM** est un module du noyau Linux. Il transforme Linux en type 1, et on l'appelle parfois « type 1.5 ».

### Question 2 : COMMENT est-il construit ? (type 1 seulement)
La différence est la place des **pilotes (drivers)**, les logiciels qui font marcher le matériel :

| | Monolithique | Micro-noyau (microkernel) |
|---|---|---|
| **Pilotes** | **Dans** l'hyperviseur | Dans une **partition parente** (un système privilégié) |
| **Avantage** | Accès direct, rapide | Plus de matériel compatible, moins de surface d'attaque |
| **Limite** | Moins de matériel compatible | Petit détour, donc légère perte |
| **Exemple** | VMware ESXi | Microsoft Hyper-V |

## 4. La migration des VM
**Migrer** = déplacer une VM d'un serveur à un autre. C'est possible car une VM est faite de **fichiers** (encapsulation, cours 1).

**Pourquoi ?** Équilibrer la charge, faire une maintenance, réagir à une panne, économiser l'énergie.

| Type | État de la VM | Coupure |
|---|---|---|
| **Froide (cold)** | Éteinte | Longue |
| **Tiède (warm)** | En pause | Quelques secondes |
| **À chaud (live)** | Allumée | Moins d'une seconde |

**Conditions de la live migration :** stockage partagé (SAN/NAS) ou migration du stockage avant, processeurs compatibles, réseau rapide, même plateforme de gestion.

### Pre-copy ou post-copy ? ⭐
Imagine un déménagement :
- **Pre-copy** : tu envoies tes cartons **avant** de partir. La VM continue à tourner et on **recopie** les pages de mémoire modifiées (**dirty pages**). À la fin, une très courte pause.
- **Post-copy** : tu pars **tout de suite** avec le minimum, puis tu fais venir chaque carton quand tu en as besoin.

| | Pre-copy | Post-copy |
|---|---|---|
| **Démarrage à l'arrivée** | Après la copie | Immédiat |
| **Données copiées** | Parfois plusieurs fois | **Une seule fois** |
| **Risque si échec** | Faible, la source est intacte | **Élevé**, mémoire partagée entre deux serveurs |
| **Par défaut ?** | **Oui** | Non |

## 5. Les solutions du marché
- **VMware ESXi** : grandes entreprises, payant par abonnement. Migration : **vMotion**.
- **Hyper-V** : entreprises qui utilisent Windows. Migration : **Live Migration**.
- **XenServer** : environnements Citrix. Migration : **XenMotion**.
- **KVM (Proxmox)** : gratuit et open source, très utilisé dans le cloud.

> 💡 **Phrase pour l'examen**
> « La paravirtualisation exige de modifier le noyau du guest, ce qui est impossible avec un système à code fermé comme Windows. »

## 📝 À retenir
1. x86 posait problème car environ 17 instructions sensibles ne déclenchaient pas d'alerte.
2. Complète = **traduction**, para = **hypercalls**, assistée = **processeur**.
3. Type 1 / type 2 = **où**. Monolithique / micro-noyau = **comment**.
4. La live migration utilise le **pre-copy** par défaut.

## 🧠 Petit test
1. Pourquoi ne peut-on pas paravirtualiser un Windows classique ?
2. Tu installes VirtualBox sur ton PC Windows : type 1 ou type 2 ? Pourquoi ?
3. Une VM modifie sa mémoire sans arrêt. Quel est le problème avec le pre-copy ?

### Réponses
1. Il faut modifier le noyau pour ajouter les hypercalls, mais le **code source de Windows est fermé**.
2. **Type 2** (hosted) : il est installé comme une application au-dessus de Windows.
3. Il y a trop de **dirty pages** : on recopie sans arrêt, la migration est longue et charge le réseau. Le **post-copy** est mieux, car chaque page est copiée une seule fois.

---
[← Cours précédent](02_Autres_formes_de_virtualisation_Ch1.md) · [Sommaire](../README.md) · [Cours suivant →](03b_Conteneurs_et_Docker_Ch3.md)
