---
name: hydroelectricite-et-cimenterie
description: "Conception, dimensionnement, vérification, plans et notes de calcul des équipements et systèmes hydroélectriques (turbines, conduites, vannes, alternateurs, auxiliaires) et des ateliers de cimenterie (cru, four, refroidisseur, broyage, manutention, dépoussiérage), avec le choix des équipements. Déclencheurs : « turbine », « conduite forcée », « vanne », « coup de bélier », « four rotatif », « broyeur à ciment », « préchauffeur », « filtre à manches », « bilan thermique »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Hydroélectricité et cimenteries : conception et choix d'équipements

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Centrale hydroélectrique ; ligne de cuisson et de broyage.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Hydro : hauteur, débit, puissance, choix du type de turbine, calage et cavitation, conduite (pertes, coup de bélier, épaisseur), vannes, régulation, alternateur, auxiliaires.
2. Ciment : chimie du cru, bilans matière et thermique, four et préchauffeur, refroidisseur, broyeurs et séparateurs, ventilateurs, filtres, transporteurs, silos.
3. Sélection des équipements sur fiche technique et critères pondérés.
4. Plans d'implantation, schémas de procédé, notes de calcul.

## Contrôles obligatoires

- Bilan thermique bouclé.
- Coup de bélier par deux méthodes.
- Marge de cavitation.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

XLSX, DXF et PDF, STEP.

## Limites

- Donneur d'ordres public : sources publiques seulement.
- Ce cadre n'est pas encore relu par un tiers.

