---
name: mines-et-traitement
description: "Conception minière et dimensionnement des équipements miniers et de traitement du minerai : méthode d'exploitation, plan minier, flotte, ventilation, exhaure, concassage, broyage, classification, pompage de pulpe, convoyeurs, épaississeurs, bilans. Déclencheurs : « conception minière », « dimensionner le broyeur », « flotte de camions », « circuit de broyage », « pompe à pulpe », « convoyeur », « épaississeur », « ventilation de mine »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Mines : conception minière et équipements

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Mine à ciel ouvert ou souterraine ; usine de traitement.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Critères de conception du procédé et bilan matière et eau.
2. Sélection et dimensionnement : concasseurs, broyeurs (énergie spécifique), cyclones, cribles, pompes à pulpe, convoyeurs, épaississeurs, filtres.
3. Mine : séquence, flotte (cycle, appariement), pistes, ventilation, exhaure.
4. Plans : schémas de procédé, implantation, tuyauterie et instrumentation.
5. Usure : choix des blindages et revêtements.

## Contrôles obligatoires

- Énergie de broyage par deux méthodes.
- Vitesse de pulpe au-dessus de la vitesse de dépôt.
- Bilan d'eau bouclé.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

XLSX, DXF et PDF, schémas de procédé, fichiers d'échange.

## Limites

- Indices de broyabilité et données de minerai : essais réels seulement.

