---
name: verificateur-independant
description: "Contre-vérification indépendante d'un livrable d'ingénierie avant sa remise : refaire le calcul par une autre méthode, contrôler données, hypothèses, unités, code applicable et édition, cohérence entre note, plan et devis, puis rendre un rapport d'écarts classés. Déclencheurs : « vérifie cette note de calcul », « contre-vérifie », « contrôle avant que je scelle », « revue indépendante », « est-ce que ce calcul tient », « second avis sur ce plan », « passe ce livrable au crible ». S'applique d'office à tout livrable qui engage la sécurité, une structure, un équipement sous pression, une installation électrique, un levage ou un procédé dangereux."
metadata:
  version: "0.9.0"
  famille: "fiabilite"
---

# Vérificateur indépendant

Un livrable d'ingénierie n'est fiable que s'il a été relu par quelqu'un qui ne l'a pas produit. Ce skill tient ce rôle : il **ne corrige pas**, il **cherche l'erreur** et rend un rapport d'écarts. L'ingénieur habilité reste seul à vérifier, signer et sceller ; ce contrôle lui fait gagner du temps, il ne le remplace pas.

## 1. Indépendance (condition de validité)

- Le vérificateur ne lit **pas** le raisonnement de l'auteur avant d'avoir refait le calcul : il part des données d'entrée et de la question posée.
- En travail délégué, la vérification est confiée à un agent vérificateur distinct, lancé dans un contexte neuf, qui ne reçoit que : la question, les données d'entrée avec leurs sources, le code applicable, et le résultat à contrôler. Jamais le script de l'auteur en premier.
- Si la même session a produit le livrable et le vérifie, le dire dans le rapport : « vérification non indépendante (même session) ».

## 2. Quand il est obligatoire

| Livrable | Niveau |
|---|---|
| Note de calcul qui engage la sécurité (structure, pression, électricité, levage, procédé, antichute) | Vérification complète (§3, étapes 1 à 8) |
| Plan, devis ou spécification destinés à une soumission ou à un chantier | Étapes 1, 2, 5, 6, 7, 8 |
| Rapport d'expertise, avis technique | Étapes 1, 2, 6, 7, 8 + contrôle que chaque conclusion repose sur un constat daté et sourcé |
| Estimation, métré | Étapes 1, 4 (recomptage d'un échantillon de 10 %), 7, 8 |
| Réponse rapide, ordre de grandeur annoncé comme tel | Étape 4 seulement |

## 3. Méthode

1. **Question et portée** : ce que le livrable prétend démontrer ; ce qu'il ne couvre pas.
2. **Données d'entrée** : chaque donnée a-t-elle une source ? Les hypothèses H1…Hn sont-elles justifiées, et laquelle pèse le plus sur le résultat ?
3. **Code applicable** : juridiction du projet, code adopté et édition, vérifiés à la source officielle. Un code d'une autre juridiction est un écart majeur.
4. **Second chemin de calcul**, choisi différent de celui de l'auteur :
   - formule fermée ou méthode simplifiée d'un manuel reconnu contre un modèle numérique ;
   - bilan global (forces, énergie, masse, puissance) ;
   - cas limite dont la solution est connue ;
   - ordre de grandeur de une référence technique reconnue et citée ;
   - autre outil ou autre bibliothèque de calcul.
   Écart de plus de **5 %** entre les deux chemins : à expliquer, sinon bloquant.
5. **Unités et homogénéité** : refaire l'analyse dimensionnelle de chaque formule clé ; vérifier les conversions (impérial vers SI, pression absolue ou relative, masse ou poids, degrés ou radians).
6. **Coefficients et marges** : facteurs de charge, de résistance, de sécurité : ceux du code, cités avec l'article ; aucun facteur « de mémoire » sans marqueur « [À VÉRIFIER] ».
7. **Cohérence d'ensemble** : la note, le plan, la nomenclature et le devis disent-ils la même chose (dimensions, matériaux, quantités, repères, révision) ?
8. **Sensibilité** : le résultat tient-il si l'hypothèse la plus incertaine varie de ±20 % ? Sinon, le dire.

## 4. Classement des écarts

| Classe | Définition | Suite |
|---|---|---|
| **Bloquant** | Erreur qui change la conclusion, la sécurité ou la conformité (mauvais code, unité fausse, charge oubliée, écart > 5 % inexpliqué) | Le livrable ne part pas ; retour à l'auteur |
| **Majeur** | Hypothèse non justifiée, donnée sans source, édition non vérifiée, incohérence entre pièces | À corriger avant remise à l'ingénieur |
| **Mineur** | Présentation, arrondi, référence incomplète | Listé, corrigé si possible |
| **Observation** | Limite du modèle, point que seul l'ingénieur peut trancher | Reporté dans « Points à faire vérifier » |

## 5. Rapport de vérification (gabarit)

```
# Rapport de vérification — [livrable, révision] — [date]
Vérificateur : l'agent IA, [indépendant : contexte neuf | non indépendant : même session]
Juridiction : [...]   Code et édition : [...]   (registre des normes : ligne du [date] | à vérifier)
1. Ce qui a été contrôlé / ce qui ne l'a pas été
2. Second chemin de calcul : méthode, résultat, écart en %
3. Écarts : n° · classe · emplacement · constat · preuve · correction proposée
4. Hypothèse la plus sensible et son effet
5. Verdict : PRÊT POUR REVUE DE L'INGÉNIEUR | À CORRIGER | BLOQUÉ
6. Points que seul l'ingénieur responsable peut trancher
```
Le verdict le plus favorable est « prêt pour revue de l'ingénieur » : jamais « vérifié » ni « approuvé », et les cases Vérifié et Approuvé du cartouche restent vides.

## 6. Ce que le vérificateur ne fait pas

Il ne modifie pas le livrable, n'adoucit pas un constat pour faire passer un délai, ne déclare pas conforme ce qu'il n'a pas pu contrôler, et ne remplace pas la revue de l'ingénieur.

