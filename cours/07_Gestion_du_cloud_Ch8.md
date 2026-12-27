# Cours 7 : la gestion du cloud

## 1. L'idée
**Gérer le cloud** = utiliser des outils pour **faire fonctionner, surveiller et optimiser** tout ce qui tourne dedans.

**Pourquoi de nouveaux outils ?** Avant, tu gérais 20 serveurs fixes dans une salle. Dans le cloud, des milliers de VM apparaissent et disparaissent, sur plusieurs sites.

| Gestion classique | Gestion du cloud |
|---|---|
| Machines physiques | Ressources virtuelles |
| Liste fixe | Liste qui change sans arrêt |
| Un seul site | Plusieurs sites et fournisseurs |
| À la main | **Automatique** |

## 2. FCAPS ⭐⭐
Ce sont les 5 fonctions classiques de la gestion réseau. Elles **restent** dans le cloud, mais la façon de faire change :

| Lettre | Fonction | Avant | Dans le cloud |
|---|---|---|---|
| **F** | Fault (pannes) | Réparation à la main | **Auto-healing** : réparation automatique |
| **C** | Configuration | Appareil par appareil | **Infrastructure as Code** (Terraform) |
| **A** | Accounting (comptes) | Liste du matériel | Paiement à l'usage |
| **P** | Performance | Surveiller les liens | **Auto-scaling** |
| **S** | Security | Pare-feu à l'entrée | **IAM**, chiffrement, conformité |

💡 **Infrastructure as Code** = décrire tes serveurs dans un **fichier**, et l'outil les crée tout seul.

## 3. Les 5 piliers
1. **Orchestration** : automatiser le déploiement et la gestion des ressources.
2. **Coûts** : éviter le gaspillage. **Rightsizing** = choisir la bonne taille de machine.
3. **Sécurité et conformité** : protéger et respecter les lois.
4. **Performance** : surveiller en temps réel.
5. **Automatisation des opérations** : tâches répétitives et incidents.

L'outil de gestion doit lui-même être « cloudy » : **payé à l'usage, extensible, accessible partout, basé sur des standards**.

## 4. Les défis ⭐

| Défi | Problème | Solution |
|---|---|---|
| **Échelle** | Un seul outil central est débordé (**goulot d'étranglement**) | Collecte **distribuée**, par région |
| **Niveaux d'abstraction** | Un outil séparé pour IaaS, PaaS et SaaS (**silos**) | Une gestion **unifiée** |
| **Fédération** | Plusieurs fournisseurs à surveiller | Une **vue unique** |
| **Dynamisme** | Tout change sans arrêt | S'adapter en **temps réel** |

S'ajoute le **marché** : beaucoup de vendeurs sans standard commun pour les couches hautes (applications), très peu de vendeurs mais des standards forts pour les couches basses (matériel).

## 5. Le monitoring (surveillance)
C'est une boucle : **Collecter → Analyser → Alerter → Agir**.

**3 familles d'indicateurs :**
- **Performance** : **latence** (délai), **débit** (quantité traitée), temps de réponse.
- **Fiabilité** : disponibilité, MTBF, MTTR.
- **Sécurité** : résistance aux attaques **DDoS** (trop de fausses demandes), contrôle d'accès.

On surveille **6 couches** : services, navigateur, application, infrastructure cloud, machine, réseau.

## 6. Le calcul de disponibilité ⭐⭐
- **MTBF** : temps moyen de fonctionnement **entre deux pannes**.
- **MTTR** : temps moyen pour **réparer**.

> **Disponibilité = MTBF / (MTBF + MTTR)**

**Exemple :** ça marche 990 h, puis la réparation prend 10 h.
990 / (990 + 10) = 0,99 = **99 %**

**Pour l'améliorer :** augmenter le MTBF (machines de secours) ou réduire le MTTR (alertes, automatisation).

| Disponibilité | Arrêt maximal par an |
|---|---|
| 99 % | 3,65 jours |
| 99,9 % | 8,76 heures |
| 99,99 % | 52,6 minutes |
| 99,999 % | 5,26 minutes |

👉 Chaque « 9 » ajouté **divise l'arrêt par 10**.

## 7. Monitoring ou observabilité ? ⭐
- **Monitoring** : « **Y a-t-il** un problème ? » Comme un thermomètre qui montre la fièvre.
- **Observabilité** : « **Pourquoi** ? » Comme les analyses du médecin.

**Les 3 piliers de l'observabilité :**
- **Metrics** : des chiffres (CPU à 90 %).
- **Logs** : le journal des événements (« erreur à 10h05 »).
- **Traces** : le chemin d'**une** requête à travers les services.

## 8. Les outils

| Outil | Pour |
|---|---|
| **CloudWatch** | AWS |
| **Azure Monitor** | Azure |
| **Google Cloud Monitoring** | Google Cloud |
| **Prometheus + Grafana** | Plusieurs clouds, open source |

**Exemple CloudWatch :** CPU trop haut → **alarme** → notification (SNS) ou **Auto Scaling** qui ajoute une machine.

## 9. L'avenir
- **AIOps** : l'IA prévoit les pannes.
- **FinOps** : finance et technique contrôlent les coûts ensemble.
- **Serverless et conteneurs** : suivre des ressources qui vivent quelques secondes.
- **Multi-cloud unifié** : un seul outil pour tous les clouds.

## 10. Qui crée les ressources à la demande ? ⭐
C'est l'**orchestrateur** (ou plateforme de gestion du cloud). Dans un cloud privé, c'est par exemple **OpenStack** (son composant **Nova** gère les VM). Pour les conteneurs, c'est **Kubernetes**.

| Élément | Rôle | Image |
|---|---|---|
| **Monitoring** | Voit qu'il y a un problème | Les yeux |
| **Observabilité** | Aide à comprendre pourquoi | Le médecin |
| **Orchestrateur** | Décide et commande | Le cerveau |
| **Hyperviseur** | Crée et fait tourner les VM | Les mains |

**Exemple du scaling automatique :**
1. **Monitoring** : « le CPU est à 90 % », il lance une alarme.
2. **Auto Scaling** : « il faut une VM de plus ».
3. **Orchestrateur** : il choisit le serveur et donne l'ordre.
4. **Hyperviseur** : il crée la VM.

⚠️ **Terraform** n'est pas l'orchestrateur : il **envoie** une demande au cloud à partir d'un fichier.

> 💡 **Metrics, traces, logs : dans quel ordre ?**
> **Metrics** : « le site est lent » (on voit le problème). **Traces** : « c'est le service paiement » (on trouve où). **Logs** : « connexion à la base refusée » (on comprend la cause).

## 📝 À retenir
1. **FCAPS** : pannes, configuration, comptes, performance, sécurité.
2. 4 défis : **échelle, abstraction, fédération, dynamisme**.
3. Disponibilité = **MTBF / (MTBF + MTTR)**.
4. Monitoring = **quoi**, observabilité = **pourquoi** (metrics, logs, traces).

## 🧠 Petit test
1. Un service marche 998 h, puis sa réparation prend 2 h. Quelle est sa disponibilité ?
2. Un serveur tombe et le cloud le remplace tout seul. Quelle lettre de FCAPS ?
3. Ton site est lent et tu cherches **quel service** ralentit la requête. Metrics, logs ou traces ?

### Réponses
1. 998 / (998 + 2) = 0,998 = **99,8 %**. N'oublie pas les parenthèses.
2. **F** (Fault) : c'est l'auto-healing.
3. Les **traces** : elles suivent une requête et montrent le temps passé dans chaque service.

---
[← Cours précédent](06_Public_prive_communautaire_hybride_Ch7.md) · [Sommaire](../README.md)
