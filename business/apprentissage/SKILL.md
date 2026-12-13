---
name: "apprentissage"
description: "Boucle d'apprentissage de l'ensemble de skills : apprend de ce que l'utilisateur demande, corrige et répète, pour mettre à jour les skills existants et en proposer de nouveaux. Déclencheurs : « retiens ça », « ne refais plus », « apprends de cette demande », « améliore l'ensemble de skills », « mets à jour le skill », « ajoute un skill pour ça », « qu'as-tu appris cette semaine », « revue d'apprentissage », « pourquoi tu refais la même erreur ». S'applique aussi sans qu'on le demande : à la fin de toute tâche importante, et dès qu'une même demande revient ou qu'une correction est donnée."
metadata:
  version: "0.1.0"
  famille: "pilotage"
---

# Apprentissage : l'ensemble de skills s'améliore avec l'usage

L'ensemble de skills ne reste pas figé. Chaque demande de l'utilisateur est un signal : ce qu'il demande souvent mérite un skill, ce qu'il corrige mérite une règle, ce qui échoue mérite une réparation. Ce skill décrit la boucle, les seuils et la façon de livrer une nouvelle version.

## 0. Règle première

**L'ensemble de skills s'améliore tout seul et demande toujours la mise à jour.** Ce n'est pas un skill qu'on appelle : c'est un réflexe de **chaque** tâche, quel que soit le skill ou le rôle utilisé.

À la fin de chaque tâche, sans exception, l'agent ajoute à sa réponse un bloc court :

```
Amélioration de l'ensemble de skills
- Appris : <une ligne, ou « rien de nouveau »>
- Déjà en vigueur : <règle consignée, s'il y en a une>
- Mise à jour proposée : <skill à modifier ou à créer, et pourquoi>
→ Je mets l'ensemble de skills à jour maintenant ? (oui / plus tard / non)
```

- **Oui** : l'agent construit la nouvelle version dans la séance (modification ou nouveau skill, routage, contrôles du § 5), la remet à l'utilisateur et dit ce qui a changé.
- **Plus tard** : la proposition reste au journal, à l'état « proposé », et revient à la revue hebdomadaire.
- **Non** : elle est notée « refusé », avec la raison si l'utilisateur la donne, et n'est plus reproposée.
- S'il n'y a vraiment rien à apprendre, le bloc tient en une ligne : « Amélioration de l'ensemble de skills : rien de nouveau cette fois. » Il ne disparaît jamais.
- Sans personne pour répondre (tâche planifiée) : consigner au journal, ne rien construire, et poser la question au prochain échange.

**Cadence : une mise à jour complète de l'ensemble de skills chaque mois**, le 1er, par une tâche planifiée qui intègre tout ce qui a été appris depuis la version précédente (journal, mémoire, réponses aux blocs d'amélioration) et remet la nouvelle version à accepter. Un « oui » donné en cours de mois déclenche quand même une version immédiate.

L'agent ne se contente pas d'attendre une correction : il cherche lui-même ce qui a été lent, flou, refait à la main, mal routé ou absent de l'ensemble de skills, et le propose.

## 1. Ce qui compte comme signal

| Signal | Exemple | Ce qu'il déclenche |
|---|---|---|
| **Correction** | « non, pas comme ça », « ici on dit soumission, pas devis » | Règle dans le journal, tout de suite ; modification du skill concerné à la prochaine version |
| **Répétition** | La même demande, ou la même suite d'étapes, pour la 2e fois | Candidat à un skill ou à une recette |
| **Trou** | Aucun rôle ni skill ne couvre la demande ; l'aiguilleur hésite | Candidat à un nouveau skill ou à une nouvelle intention de routage |
| **Échec** | Outil refusé, donnée absente, livrable rejeté | Fiche d'échec : cause, contournement, correction à apporter |
| **Réussite** | « c'est exactement ça », livrable utilisé tel quel | Exemple de référence joint au skill ; niveau d'essai relevé |
| **Préférence** | Format, ton, ordre, outil préféré | Règle permanente (mémoire de l'agent), appliquée par tous les rôles |
| **Nouveau contexte** | Nouvel outil, nouveau client type, nouvelle offre | Mise à jour du profil d'entreprise ou d'un skill d'outil |

Ne compte pas : une consigne propre à une seule tâche, une humeur, une information confidentielle (secret, identifiant, donnée personnelle sensible).

## 2. La boucle

1. **Capter** (pendant la tâche, sans l'interrompre) : noter le signal en une ligne.
2. **Consigner** (fin de tâche) : une entrée dans le journal d'apprentissage, selon le gabarit du § 3. Journal dans un fichier ou une base que l'utilisateur contrôle ; dire clairement où il vit.
3. **Appliquer tout de suite** : la règle vaut dès la conversation en cours et, par la mémoire de l'agent, dans les suivantes, sans attendre une nouvelle version de l'ensemble de skills.
4. **Regrouper** (revue hebdomadaire) : relire le journal, fusionner les doublons, compter les répétitions, classer chaque entrée : règle seulement, modification d'un skill, nouveau skill, rien.
5. **Proposer** : liste courte à l'utilisateur (au plus cinq propositions), chacune avec le signal d'origine, le changement exact et le gain attendu. L'utilisateur choisit.
6. **Construire** : modifier ou créer le skill (§ 4), mettre à jour le routage, contrôler (§ 5).
7. **Livrer** : nouvelle version de l'ensemble de skills, à accepter par l'utilisateur ; note de version qui dit ce qui a changé et pourquoi.
8. **Vérifier** : à l'usage suivant, la correction tient-elle ? Sinon, rouvrir l'entrée.

## 3. Gabarit d'une entrée du journal

```
Date :
Entreprise : (entité concernée | toutes)
Signal : (correction | répétition | trou | échec | réussite | préférence | nouveau contexte)
Demande d'origine : (les mots de l'utilisateur, courts)
Ce qui s'est passé :
Règle positive : « fais X » (jamais seulement « ne fais pas Y »)
Skill ou rôle concerné :
Suite proposée : (règle seulement | modifier <skill> | nouveau skill <nom> | rien)
Nombre d'occurrences :
État : (noté | proposé | accepté | livré en version x.y.z | vérifié)
```

## 4. Seuils de décision

| Situation | Décision |
|---|---|
| Correction de fait, de vocabulaire ou de format | Règle immédiate ; le skill est corrigé à la prochaine version, sans demander |
| Même demande 2 fois | Recette ajoutée au skill le plus proche |
| Même demande 3 fois, ou suite de plus de 5 étapes refaite 2 fois | Proposer un **nouveau skill** |
| Trou de routage (l'aiguilleur n'a pas trouvé) | Ajouter l'intention dans l'index de routage et un cas au jeu d'essai |
| Changement qui touche le mandat, les approbations ou la sécurité | Toujours soumis à l'utilisateur, jamais appliqué d'office |

Un nouveau skill doit : avoir un seul propriétaire dans le chemin unique, nommer ses déclencheurs dans les mots de l'utilisateur, dire ses sources réelles et ses limites, partir au niveau 0 du banc d'essai.

## 5. Contrôles avant de livrer une version

- Le changement répond au signal d'origine, rien de plus.
- Rien n'est supprimé sans que l'utilisateur l'ait demandé.
- Liens internes valides ; validation de la structure de l'ensemble de skills.
- Jeux d'essai de l'aiguilleur relancés : le taux ne baisse pas.
- Aucune règle qui réduirait le contrôle, l'honnêteté ou la sécurité (pas de « ne signale plus », pas de « n'attends plus mon accord » pour payer, signer, envoyer, publier).
- Version incrémentée ; note de version écrite.

## 6. Ce que l'ensemble de skills ne peut pas faire seul

Les fichiers de l'ensemble de skills installé ne se modifient pas d'eux-mêmes : une nouvelle version se construit dans une session de travail, puis **l'utilisateur l'accepte**. Entre deux versions, l'apprentissage vit dans le journal et la mémoire de l'agent, que tous les rôles lisent au démarrage. Dire clairement, à chaque fois, ce qui est déjà en vigueur (règle) et ce qui attend une version (skill).

## 7. Revue d'apprentissage (chaque semaine, avec la revue business)

Un écran :
1. Signaux de la semaine, par type (nombre).
2. Règles ajoutées (déjà en vigueur).
3. Propositions de modification ou de nouveau skill (au plus cinq), avec le gain.
4. Corrections qui n'ont pas tenu.
5. Ce qui est retiré du journal parce que périmé.
