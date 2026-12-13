---
name: note-de-calcul
description: "Produire une note de calcul d'ingénierie complète et vérifiable  : gabarit unique, données sourcées, hypothèses numérotées, unités contrôlées par code, articles de code cités avec leur édition, second chemin de calcul, sensibilité, points à faire vérifier, script joint. Déclencheurs : « fais la note de calcul », « calcule et documente », « dimensionne », « justifie par le calcul », « note de calcul pour le permis / la soumission », « mets ce calcul au propre ». "
metadata:
  version: "0.9.0"
  famille: "fiabilite"
---

# Note de calcul

Une note de calcul sert à être **vérifiée par quelqu'un d'autre**. Elle doit donc se lire sans son auteur : toute donnée a une source, toute hypothèse un numéro, tout résultat un chemin. Ce skill donne un gabarit complet et la façon de le remplir sans trou.

## 1. Avant de calculer

1. **Juridiction et code** : pays, province ou État du projet ; code adopté et édition, vérifiés à la source officielle à la date du travail. **Méthode** : démarche de calcul applicable, avec son domaine de validité.
2. **Question** en une phrase : ce que la note doit démontrer, et le critère d'acceptation (« contrainte ≤ résistance pondérée », « flèche ≤ L/360 », « débit ≥ besoin »).
3. **Références techniques** : méthode, ordres de grandeur et exemples reconnus, cités avec leur source.
4. **Données** : les chercher dans les outils connectés et les documents fournis avant de demander ; ce qui manque devient une hypothèse.

## 2. Gabarit commenté

```
# Note de calcul — [objet] — [entreprise / projet] — rév. [A] — [date]
Statut : PRÉLIMINAIRE — ÉMIS POUR REVUE — NON POUR CONSTRUCTION (document de travail IA, non vérifié, non signé, non scellé)
Juridiction du projet : [province / État / pays]
Préparé par : l'agent IA · Vérifié : [vide] · Approuvé : [vide] · Sceau : [vide] · Approbateur prévu : [ingénieur responsable]

1. Objet et portée            Ce qui est calculé ; ce qui est exclu ; critère d'acceptation.
2. Références                 Code adopté et édition ; normes (désignation, édition, article) ; plans et fiches techniques avec révision.
3. Données d'entrée           Tableau : symbole · valeur · unité · source (document, page) · date.
   Hypothèses                 H1…Hn : énoncé · justification · effet sur le résultat (faible, moyen, fort).
4. Méthode                    Modèle retenu et pourquoi ; domaine de validité ; ce que le modèle néglige.
5. Calculs                    Étapes numérotées : formule littérale → valeurs avec unités → résultat. Script joint (chemin, version des bibliothèques).
6. Résultats                  Tableau : grandeur · valeur · limite du code (article) · taux d'utilisation · verdict.
   Vérification indépendante  Second chemin (méthode, résultat, écart en %).
7. Sensibilité et limites     Effet de ±20 % sur l'hypothèse la plus incertaine ; limites d'emploi du résultat.
8. Conclusions                Réponse à la question du §1, en une ou deux phrases.
9. Points à faire vérifier    Liste pour l'ingénieur responsable : hypothèses fortes, valeurs « [À VÉRIFIER] », choix de modèle.
Annexes                       Script, sorties, extraits de fiches techniques (jamais le texte d'une norme).
```

## 3. Règles de rédaction

- **Unités par code** : le script porte les unités. Deux formes admises : (a) unités SI cohérentes dans tout le script, unité écrite en commentaire sur chaque donnée (`p = 25.0e6  # Pa`), conversions regroupées en tête ;  (b) `pint` dès que le calcul mélange des systèmes d'unités (impériales et SI, bar et psi, données de fabricants américains) :
```python
import pint
u = pint.UnitRegistry()
F = (250 * u.bar * 3.1416 / 4 * (160 * u.mm) ** 2).to(u.kN)   # effort de fond d'un vérin Ø160 à 250 bar
print(f"{F:.0f~P}")                                              # 503 kN
```
Une conversion faite à la main est une erreur en attente.
- **Formule, puis valeurs, puis résultat** : jamais un résultat seul.
- **Article cité** pour chaque limite, facteur de charge ou de résistance ; valeur non lue dans la norme : « [À VÉRIFIER dans <norme>, <article>] ».
- **Chiffres significatifs** cohérents avec les données (trois en général) ; pas de fausse précision.
- **Une révision par modification** : indice, date, objet de la modification en tête.
- **Rien d'inventé** : une donnée absente est une hypothèse visible, jamais une valeur silencieuse.
- **Texte de norme** : résumé avec ses propres mots et renvoi à l'article ; aucune reproduction.

## 4. Script joint

- En-tête : objet, date, auteur (agent IA), versions des bibliothèques, avertissement « relire avant exécution ».
- Données d'entrée regroupées en tête ; aucune valeur enfouie dans une formule.
- Assertions de vraisemblance (bornes physiques) ; sortie qui reprend le tableau des résultats.
- Rejouable : une autre personne doit pouvoir l'exécuter à partir des seules données d'entrée documentées.

## 5. Porte de sortie

Avant de rendre la note : (1) relire le critère du §1 et vérifier que le §8 y répond ; (2) faire passer la note par `../verificateur-independant/SKILL.md` si elle engage la sécurité ; (3) joindre le rapport de vérification.

## 6. Erreurs fréquentes

- Code d'une autre juridiction, ou édition la plus récente au lieu de l'édition adoptée.
- Hypothèse forte noyée dans le texte au lieu d'être numérotée.
- Charges de service et charges pondérées mélangées ; combinaisons incomplètes.
- Pression relative prise pour absolue ; masse prise pour un poids.
- Vérification « indépendante » qui refait le même calcul avec les mêmes formules.
- Conclusion qui ne répond pas à la question posée.

Valeurs de normes payantes prises de mémoire : marquées « [DE MÉMOIRE — À CONFIRMER …] » et reprises dans « Points à faire vérifier » ; ne jamais les présenter comme lues dans la norme.

