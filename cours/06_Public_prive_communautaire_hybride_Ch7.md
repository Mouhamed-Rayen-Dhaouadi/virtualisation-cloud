# Cours 6 : public, privé, communautaire, hybride

## 1. L'idée
- **Modèle de service** (cours 5) = **QUOI** : qu'est-ce que je loue ?
- **Modèle de déploiement** (ce cours) = **OÙ et POUR QUI** : où est le cloud, qui le gère, qui y a accès ?

👉 Les deux se combinent : on peut avoir du IaaS dans un cloud public **ou** privé.

## 2. Les 4 modèles avec le transport ⭐⭐

| Modèle | Image | Pour qui ? | Exemple |
|---|---|---|---|
| **Public** | Le **bus** | Tous ceux qui paient | AWS, Azure, Google Cloud |
| **Privé** | Ta **voiture** | **Une seule** organisation | OpenStack, VMware, Proxmox |
| **Communautaire** | Un **covoiturage** entre collègues | Plusieurs organisations avec les **mêmes besoins** | Hôpitaux, universités, AWS GovCloud |
| **Hybride** | Voiture **+** bus | Combine **au moins 2** clouds | Azure Arc, AWS Outposts |

## 3. Sur site ou externalisé ?
Le privé et le communautaire existent en 2 versions :
- **On-site (sur site)** : dans les locaux de l'organisation (ou d'un membre).
- **Outsourced (externalisé)** : chez un fournisseur, mais toujours **réservé** à l'organisation ou au groupe.

⚠️ **Piège :** un cloud privé n'est donc **pas forcément chez toi**. « Privé » veut dire **réservé**, pas « dans mes locaux ».

## 4. Le périmètre de sécurité
C'est la **frontière** qui décide qui peut entrer. Deux mots à connaître :
- **Contrôle** : **décider** qui accède aux données.
- **Visibilité** : **voir** ce qui se passe et qui y accède.

Dans le cloud, tu laisses une partie des deux au fournisseur.

## 5. Avantages et limites

| | ✅ Avantages | ❌ Limites |
|---|---|---|
| **Public** | Pas d'achat au départ, très élastique, peu de gestion | Peu de contrôle, matériel partagé, dépend d'Internet et du fournisseur |
| **Privé** | Contrôle fort, ressources isolées | Cher, moins élastique, demande des experts |
| **Communautaire** | Coûts partagés, mêmes règles et mêmes lois | Accord entre membres nécessaire, sécurité limitée par le **membre le plus faible** |
| **Hybride** | Souple, bon équilibre coût/sécurité, reprise après une panne | **Complexe** : relier les clouds, gérer les identités partout |

## 6. Le privé est-il plus sûr ? ⭐
**Non, pas automatiquement.** Ce qui change, c'est **qui est responsable** :
- **Privé** : l'organisation doit **tout protéger** : matériel, hyperviseur, mises à jour. (En version externalisée, une partie passe à l'hébergeur.)
- **Public** : la responsabilité est **partagée**, et le fournisseur a de grandes équipes de sécurité.

👉 Une voiture privée mal entretenue peut être plus dangereuse qu'un bus.

## 7. L'hybride et le cloud bursting ⭐
**Cloud bursting** = « déborder » vers le public pendant un pic.

Exemple d'une boutique en ligne :
- Toute l'année, elle utilise son cloud **privé**.
- Pendant les soldes, il est plein : le surplus de trafic part vers le cloud **public**.
- Après les soldes, elle arrête le public et **ne paie plus**.

Les données sensibles (clients, paiements) restent dans le privé.

**Pour sécuriser un hybride :**
1. Les **mêmes règles** partout.
2. Un seul système d'identités (**IAM** : qui a droit à quoi).
3. **Segmenter** le réseau, pour limiter les dégâts d'une attaque.
4. **Chiffrer** les données stockées et transportées.

## 8. Comparaison rapide

| | Public | Privé sur site | Communautaire | Hybride |
|---|---|---|---|---|
| **Contrôle** | Limité | Complet | Partiel | Variable |
| **Élasticité** | Forte | Limitée | Moyenne | Forte grâce au public |
| **Réseau** | Internet | Interne | Liens entre membres | Liens entre clouds |
| **Complexité** | Faible | Élevée | Élevée à très élevée | Très élevée |

## 9. Quand une entreprise a-t-elle besoin du cloud ?

| Organisation | Son besoin | Sa solution |
|---|---|---|
| **Netflix** | Une grosse panne en 2008, puis beaucoup plus d'utilisateurs | **Public** (AWS) |
| **CERN** | Énormément de calculs, beaucoup d'équipes | **Privé** (OpenStack) |
| **Boutique en ligne** | 10 fois plus de visites pendant les soldes | **Hybride** ou public |
| **Administrations américaines** | Données sensibles, lois strictes | **AWS GovCloud** (communautaire selon le cours) |

**Contre-exemple :** vers 2016, **Dropbox** a quitté AWS pour une grande partie de son stockage. Quand la demande est grande et stable, ses propres serveurs peuvent coûter moins cher.

👉 Tu **loues** une voiture si tu en as besoin de temps en temps, tu l'**achètes** si tu roules tous les jours.

> 💡 **Phrase pour l'examen**
> « Le cloud privé n'est pas automatiquement plus sûr : il donne plus de contrôle, mais l'organisation porte presque toute la responsabilité de la sécurité. »

## 📝 À retenir
1. Service = **quoi**, déploiement = **où et pour qui**.
2. Public = tous, privé = **une** organisation, communautaire = **un groupe**, hybride = **un mélange**.
3. Privé = **réservé**, pas forcément sur site ni plus sûr.
4. **Cloud bursting** = déborder vers le public pendant un pic.

## 🧠 Petit test
1. Une banque utilise un cloud réservé à elle seule, hébergé chez un fournisseur. Quel modèle est-ce, exactement ?
2. Cinq hôpitaux partagent un cloud avec les mêmes règles de confidentialité. Quel modèle, et quel est son point faible ?
3. Ton ami dit : « Le cloud privé est toujours plus sûr que le public. » Que lui réponds-tu ?

### Réponses
1. Un cloud **privé externalisé** (outsourced).
2. **Communautaire**. Point faible : la sécurité dépend du **membre le plus faible**. Il faut aussi un accord entre les membres.
3. Non, pas automatiquement. Le privé donne plus de contrôle, mais il faut les **compétences** pour tout protéger. Le fournisseur public a de grandes équipes de sécurité.

---
[← Cours précédent](05_IaaS_PaaS_SaaS_Ch6.md) · [Sommaire](../README.md) · [Cours suivant →](07_Gestion_du_cloud_Ch8.md)
