# Cours 4 : les bases du cloud

## 1. L'idée
**Avant :** tu achètes tes serveurs, tu les installes et tu les répares.
**Avec le cloud :** tu **loues** de la puissance par Internet et tu paies ce que tu utilises, comme l'électricité. Tu n'achètes pas une centrale électrique pour allumer une lampe.

👉 On passe de **posséder** à **consommer**, donc du **CapEx** (achat) à l'**OpEx** (dépenses d'usage).

**L'évolution :** mainframe (1970) → client/serveur (1980) → web (1990) → SOA, des services réutilisables (2000) → cloud (2010).

## 2. La définition du NIST ⭐
Le **NIST** est l'organisme américain qui a écrit la définition de référence (document **SP 800-145**). En français simple :

> Le cloud est un modèle qui donne un accès **par le réseau**, **à la demande**, à un **ensemble partagé** de ressources (réseaux, serveurs, stockage, applications), **rapides à obtenir et à libérer**, avec **peu d'effort de gestion**.

**Ses 3 bases :**
- **Outsourcing** (externalisation) : confier un service à une autre entreprise.
- **Virtualisation** : cours 1 à 3.
- **Partage des ressources** : plusieurs clients sur le même matériel. C'est le **multi-tenant** (tenant = client locataire).

## 3. Les 5 caractéristiques ⭐⭐
Sans ces 5 points, ce n'est pas vraiment du cloud selon le NIST :

| Caractéristique | Idée simple | Exemple |
|---|---|---|
| **Libre-service à la demande** | Tu te sers seul, sans appeler personne | Créer une VM en quelques clics |
| **Accès réseau étendu** | Depuis n'importe quel appareil | PC, téléphone, tablette |
| **Mise en commun (pooling)** | Ressources partagées entre clients | Tu ne sais pas sur quel serveur tu es |
| **Élasticité rapide** | Ça grandit et ça diminue vite | Plus de serveurs pendant les soldes |
| **Service mesuré** | Un compteur, tu paies l'usage | Facture selon les heures et les Go |

## 4. L'élasticité : horizontal ou vertical ? ⭐
Imagine un restaurant trop plein :

| | Horizontal | Vertical |
|---|---|---|
| **Image** | **Ajouter des serveurs** (employés) | Prendre un employé **plus fort** |
| **Action** | Changer le **nombre** de machines | Changer la **taille** de la machine |
| **Vocabulaire** | Scale **out** / **in** | Scale **up** / **down** |
| **Limite** | L'application doit savoir se répartir | Taille maximale, souvent une **coupure** |

👉 Le cloud préfère souvent l'**horizontal** : si une machine tombe, les autres continuent.

## 5. L'exemple d'AWS
- **Région** : une zone géographique, comme Paris. On la choisit selon la distance, la loi et le prix.
- **Zone de disponibilité (AZ)** : un ou plusieurs data centers isolés. Une région en a **au moins 3**.
- **Edge location** : petit site proche des utilisateurs, qui garde des copies pour aller plus vite.

```
Région Paris (eu-west-3)
├── AZ eu-west-3a → data centers
├── AZ eu-west-3b → data centers
└── AZ eu-west-3c → data centers
```

👉 Chaque AZ a sa propre électricité et son propre réseau. Pour résister à une panne, on utilise **au moins 2 AZ**.

## 6. Cloud, grid ou cluster ?

| | Cloud | Grid | Cluster |
|---|---|---|---|
| **Propriétaire** | Un fournisseur | **Plusieurs** organisations | **Une** organisation, un site |
| **Élasticité** | Rapide | Non | Limitée |
| **Paiement** | À l'usage | Collaboratif | Achat du matériel |
| **Usage** | Entreprises, public | Science (CERN) | Calcul intensif |

## 7. Les 5 acteurs du NIST ⭐
Comparons avec un achat en ligne :

| Acteur | Rôle | Image |
|---|---|---|
| **Consumer** | Utilise le service | Le client |
| **Provider** | Fournit le service (AWS, Azure) | Le magasin |
| **Broker** | Intermédiaire entre client et fournisseurs | Le comparateur ou l'agent |
| **Auditor** | Contrôle de façon **indépendante** | L'inspecteur |
| **Carrier** | **Transporte** les données (réseau, télécom) | Le livreur |

⚠️ **Piège : les 3 rôles du broker**
- **Intermédiation** : **améliore** un service existant (ajoute de la sécurité, par exemple).
- **Agrégation** : **combine** plusieurs services en un seul. La combinaison est fixe.
- **Arbitrage** : **choisit** le meilleur service selon le prix ou la performance. Le choix peut changer.

## 8. Marché et tendances
- **AWS, Azure et Google Cloud** ont plus de 60 % du marché.
- **Serverless** : tu envoies ton code sans gérer de serveur.
- **Edge computing** : traiter les données près de l'utilisateur.
- **Multi-cloud** : utiliser plusieurs fournisseurs.
- **Cloud souverain** : les données restent sous la loi du pays.
- Autres : conteneurs avec Kubernetes, et cloud pour l'IA (GPU).

## 9. Virtualisation ou cloud ? ⭐
Des serveurs avec la virtualisation **ne suffisent pas** pour avoir un cloud. Il faut ajouter une **couche de gestion**.

- **Virtualisation seule** : une cuisine avec un cuisinier. Tu lui demandes, il prépare à la main.
- **Cloud** : un distributeur automatique. Tu choisis, tu es servi tout de suite, et c'est compté.

| Caractéristique | Serveurs + virtualisation | Cloud |
|---|---|---|
| **Libre-service** | ❌ Tu demandes à l'administrateur | ✅ Portail |
| **Accès réseau** | ✅ Possible | ✅ Oui |
| **Mise en commun** | ⚠️ En partie | ✅ Un pool pour tous |
| **Élasticité** | ❌ Souvent à la main | ✅ Rapide, souvent automatique |
| **Mesure** | ❌ Pas toujours | ✅ Oui |

> 💡 **Phrase pour l'examen**
> « La virtualisation est la technologie de base du cloud. Le cloud y ajoute l'automatisation, le libre-service, l'élasticité et la mesure, grâce à une couche de gestion. »

## 📝 À retenir
1. Cloud = ressources **partagées**, louées par le réseau, **à la demande**.
2. 5 caractéristiques : **libre-service, réseau, pooling, élasticité, mesure**.
3. Horizontal = **nombre**, vertical = **taille**.
4. 5 acteurs : **consumer, provider, broker, auditor, carrier**.

## 🧠 Petit test
1. Un site passe de 2 à 10 serveurs pendant les soldes, puis revient à 2. Quelle caractéristique, et quel type de scaling ?
2. Une entreprise réunit trois services cloud en une seule offre. Quel acteur, et lequel de ses 3 rôles ?
3. Quelle est la différence entre une région et une AZ ?

### Réponses
1. L'**élasticité rapide**, avec un scaling **horizontal** : scale out (2 à 10), puis scale in (10 à 2).
2. Le **broker**, avec le rôle d'**agrégation**.
3. Une **région** est une zone géographique qui contient au moins 3 AZ. Une **AZ** est un ou plusieurs data centers isolés dans cette région.

---
[← Cours précédent](03_Virtualisation_des_serveurs_Ch2.md) · [Sommaire](../README.md) · [Cours suivant →](05_IaaS_PaaS_SaaS_Ch6.md)
