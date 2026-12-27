# Cours 1 : la virtualisation, les bases

## 1. Le problème de départ
Avant, on mettait **une application par serveur**. Chaque serveur travaillait à environ **10 %** de sa capacité : on payait donc beaucoup de machines pour rien.

**La solution :** faire tourner **plusieurs ordinateurs virtuels sur une seule machine**. L'utilisation monte à **70–80 %**. Ce regroupement s'appelle la **consolidation**.

## 2. L'idée avec un immeuble

| Immeuble | Informatique | Rôle |
|---|---|---|
| Le bâtiment | **Host** (hôte) | La machine physique |
| Le gérant | **Hyperviseur** (ou VMM) | Partage le CPU, la RAM, le disque et le réseau |
| Un appartement | **VM** (machine virtuelle) | Un faux ordinateur complet |
| Le locataire | **Guest** (invité) | Le système installé dans la VM |

👉 Le guest **croit** avoir un vrai ordinateur pour lui seul. Exemple : Linux dans VirtualBox, sur ton PC Windows.

## 3. Les 5 propriétés d'une VM ⭐
- **Compatibilité binaire** : le système s'installe sans modification (exception : la paravirtualisation).
- **Interposition** : l'hyperviseur est placé entre la VM et le matériel, et contrôle ses accès.
- **Isolation** : si une VM plante, les autres continuent.
- **Encapsulation** : toute la VM tient dans des **fichiers**. On peut donc la copier ou la sauvegarder.
- **Portabilité** : on peut la déplacer vers un autre serveur, même allumée (**live migration**).

## 4. Les 3 critères de Popek & Goldberg (1974) ⭐
Un bon hyperviseur doit respecter :
1. **Équivalence** : un programme se comporte comme sur une vraie machine.
2. **Contrôle** : l'hyperviseur reste toujours le maître des ressources.
3. **Efficacité** : la plupart des instructions vont directement au processeur.

⚠️ **Piège :** l'**émulation** (imiter un autre processeur) respecte l'équivalence, mais **pas l'efficacité**, car elle est lente.

## 5. Les 4 techniques pour les serveurs

| Technique | Idée simple |
|---|---|
| **Complète** | Le guest ne sait rien, l'hyperviseur **traduit** ses instructions sensibles |
| **Paravirtualisation** | Le guest est **modifié** et demande de l'aide à l'hyperviseur (**hypercall**) |
| **Assistée par le matériel** | Le **processeur** aide (Intel VT-x, AMD-V). C'est le standard actuel |
| **Niveau OS** | Des **conteneurs** (Docker) partagent le même noyau, le cœur du système |

On détaille les trois premières au cours 3.

## 6. Avantages et limites
- ✅ Moins de coûts et d'énergie, création d'une VM en minutes, tests faciles, reprise rapide après une panne.
- ❌ **Point unique de panne** : si le serveur tombe, toutes ses VM tombent.
- ❌ **VM sprawl** : on crée trop de VM et on les oublie.
- ❌ Petite perte de vitesse, licences complexes, et l'hyperviseur devient une cible d'attaque.

💡 **CapEx** = argent pour **acheter** (serveurs). **OpEx** = argent pour **faire fonctionner** (électricité, abonnements). Ces mots reviennent dans tout le cours.

## 7. L'histoire en une ligne
IBM (1967) → VMware sur PC (1999) → Xen (2003) → aide du processeur (2005) → KVM (2007) → Docker (2013).

> 💡 **Ne confonds pas VM et guest**
> **VM** = l'appartement : le faux ordinateur (CPU, RAM, disque virtuels). **Guest** = le locataire : le système installé dedans, avec ses applications.
> Exemple : ton PC est le **host**, la machine créée dans VirtualBox est la **VM**, le Linux installé dedans est le **guest**.

## 📝 À retenir
1. Virtualiser = **partager** une machine + **isoler** les systèmes.
2. L'**hyperviseur** crée les VM et leur distribue les ressources.
3. Une VM = des **fichiers**, donc facile à copier et à déplacer.
4. Popek & Goldberg : **équivalence, contrôle, efficacité**.

## 🧠 Petit test
1. Quelle est la différence entre host et guest ?
2. Une VM attrape un virus. Quelle propriété protège les autres ?
3. Pourquoi l'émulation n'est-elle pas une « bonne » virtualisation selon Popek & Goldberg ?

### Réponses
1. Le **host** est la machine physique. Le **guest** est le système installé dans la VM, avec ses applications.
2. L'**isolation**. Attention, elle n'est pas parfaite : une faille de l'hyperviseur peut permettre une **VM escape** (sortir de la VM).
3. Elle respecte l'équivalence, mais **pas l'efficacité** : il faut traduire les instructions pour un autre processeur, donc c'est lent.

---
[Sommaire](../README.md) · [Cours suivant →](02_Autres_formes_de_virtualisation_Ch1.md)
