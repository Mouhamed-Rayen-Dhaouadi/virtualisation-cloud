# Cours 5 : IaaS, PaaS et SaaS

## 1. L'idée
Un **modèle de service** répond à la question : **qu'est-ce que je loue ?** Plus tu loues de choses prêtes, moins tu as de travail, mais **moins tu as de contrôle**.

**Pourquoi ne pas tout faire soi-même (on-premises = chez soi) ?** C'est cher à l'achat, lent à installer, long à entretenir et difficile à agrandir.

## 2. La pizza ⭐

| Modèle | Pizza | Ce que tu fais |
|---|---|---|
| **On-premises** | Faite à la maison | Tout |
| **IaaS** | Achetée crue, à cuire chez toi | Une partie du travail |
| **PaaS** | Livrée | Tu prépares juste la table |
| **SaaS** | Au restaurant | Tu manges, c'est tout |

## 3. Les 3 modèles ⭐⭐

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| **Nom** | **Infrastructure** as a Service | **Platform** as a Service | **Software** as a Service |
| **Tu loues** | Des VM, du stockage, du réseau | Un environnement prêt pour ton code | Un logiciel fini |
| **Pour qui ?** | Administrateurs | **Développeurs** | Utilisateurs |
| **Contrôle** | Élevé | Moyen | Faible |
| **Paiement** | Heures de VM, Go | Usage de la plateforme | Abonnement par utilisateur |
| **Exemples** | AWS EC2, Azure VM | Heroku, Google App Engine | Gmail, Microsoft 365, Zoom |

**Avec ton projet Spring Boot :**
- **IaaS** : tu loues une VM, tu installes Linux, Java et MySQL, puis tu lances ton JAR.
- **PaaS** : tu envoies ton code ou ton JAR, la plateforme s'occupe du reste.
- **SaaS** : quelqu'un utilise ton application finie dans son navigateur.

## 4. Qui gère quoi ? ⭐⭐

| Couche | On-premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Applications | Toi | Toi | Toi | Fournisseur |
| Données | Toi | Toi | Toi | Fournisseur* |
| Runtime (ex. Java) | Toi | Toi | Fournisseur | Fournisseur |
| Middleware (ex. serveur web) | Toi | Toi | Fournisseur | Fournisseur |
| Système (OS) | Toi | Toi | Fournisseur | Fournisseur |
| Virtualisation | Toi | Fournisseur | Fournisseur | Fournisseur |
| Serveurs, stockage, réseau | Toi | Fournisseur | Fournisseur | Fournisseur |

👉 **Astuce :** en IaaS, tu gères **à partir de l'OS**. En PaaS, seulement **l'application et les données**. En SaaS, presque rien.

(*) C'est le schéma classique. Dans la réalité, en SaaS, tu restes responsable de **tes accès** et de ce que tu mets dans l'application. Ce partage s'appelle la **responsabilité partagée**.

## 5. Lequel choisir ?

| Modèle | Bon choix | Mauvais choix |
|---|---|---|
| **IaaS** | Besoin de contrôler l'OS et le réseau | Petite équipe sans administrateur |
| **PaaS** | Développer et publier vite une application | Besoin de modifier le noyau de l'OS |
| **SaaS** | Besoin standard : mail, CRM (gestion des clients) | Besoin de modifier le code du logiciel |

⚠️ **Vendor lock-in** = être **prisonnier** d'un fournisseur, car partir coûte cher. Le risque augmente : IaaS (faible à moyen) → PaaS (moyen à élevé) → SaaS (**élevé**).

## 6. Choisir un fournisseur
- **Lock-in** : est-ce facile de partir ?
- **Disponibilité** : plusieurs AZ, reprise après une panne.
- **Sécurité et lois** : chiffrement, RGPD, ISO 27001.
- **SLA** : contrat qui garantit un niveau de service, par exemple 99,99 % de disponibilité.
- Aussi : prix, technologies acceptées, régions, communauté.

## 7. Les autres modèles

| Modèle | Tu loues | Exemple |
|---|---|---|
| **FaaS** (Function) | L'exécution d'une **fonction**, lancée par un événement | AWS Lambda |
| **NaaS** (Network) | Un **réseau** (VPN, routage) | Cloudflare Magic WAN |
| **DaaS** (Desktop) | Un **bureau** virtuel (cours 2) | Amazon WorkSpaces |

⚠️ **Piège : PaaS ou FaaS ?** En PaaS, ton application reste souvent allumée. En FaaS, ta fonction démarre, travaille et s'arrête : tu paies **seulement pendant l'exécution**.

> 💡 **Phrase pour l'examen**
> « Le PaaS convient aux développeurs : le fournisseur gère l'OS, le runtime et le middleware, et le client gère seulement son application et ses données. »

## 📝 À retenir
1. **IaaS** = machines, **PaaS** = plateforme pour ton code, **SaaS** = logiciel fini.
2. De IaaS vers SaaS : **moins de contrôle, moins de travail, plus de lock-in**.
3. IaaS : tu gères depuis l'**OS**. PaaS : **application + données**.
4. **FaaS** = une fonction, payée à l'exécution.

## 🧠 Petit test
1. Une faille de sécurité touche Linux. Qui installe la mise à jour en IaaS ? Et en PaaS ?
2. Classe ces services : Gmail, AWS EC2, Heroku, AWS Lambda.
3. Deux étudiants veulent publier leur application Spring Boot vite, sans gérer de serveur. Quel modèle leur conseilles-tu, et pourquoi ?

### Réponses
1. En IaaS, **toi** (le Linux de ta VM). En PaaS, le **fournisseur**.
2. Gmail = SaaS, EC2 = IaaS, Heroku = PaaS, Lambda = FaaS.
3. Le **PaaS** : ils publient leur code sans gérer ni l'OS ni le runtime. Inconvénient : le lock-in.

---
[← Cours précédent](04_Bases_du_cloud_Ch5.md) · [Sommaire](../README.md) · [Cours suivant →](06_Public_prive_communautaire_hybride_Ch7.md)
