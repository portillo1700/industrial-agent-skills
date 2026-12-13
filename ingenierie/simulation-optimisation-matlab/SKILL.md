---
name: simulation-optimisation-matlab
description: "Construire et exploiter des modèles numériques : optimisation numérique (linéaire, non linéaire, multi-objectif, sous contraintes), modèles MATLAB et Simulink (construction, simulation, validation), dynamique des systèmes, éléments finis dans tous les logiciels (CalculiX, Code_Aster, Elmer, FEniCS, ANSYS, Abaqus, COMSOL, LS-DYNA par fichiers d'échange), mécanique des fluides numérique. Déclencheurs : « optimise », « modèle MATLAB », « Simulink », « simulation », « éléments finis », « maillage », « convergence », « fatigue », « dynamique », « CFD »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Simulation, optimisation numérique, MATLAB et éléments finis

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Tout modèle qui remplace ou complète un calcul à la main.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Question et grandeur de sortie ; critère d'acceptation.
2. Modèle le plus simple qui répond ; hypothèses numérotées.
3. Construction : MATLAB ou Simulink (script .m et modèle décrits en texte, lancés sur le poste), ou Python / Octave dans l'espace de travail.
4. Optimisation : variables, objectif, contraintes, algorithme, points de départ multiples, vérification des contraintes actives.
5. Éléments finis : géométrie, matériau, maillage, conditions aux limites, étude de convergence, réactions contre charges appliquées.
6. Validation : cas analytique connu, second logiciel ou second chemin.
7. Rapport de modèle : données, version, maillage, convergence, limites.

## Contrôles obligatoires

- Somme des réactions égale aux charges.
- Résultat stable quand on raffine le maillage.
- Optimum retrouvé depuis plusieurs départs.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

Scripts .m et .py, fichiers d'entrée CalculiX (.inp), Gmsh, STEP, cas OpenFOAM ; les logiciels commerciaux tournent sur le poste de l'utilisateur, avec ses licences. Documenter versions, entrées et pièges rencontrés.

## Fichiers natifs

Le fichier natif du logiciel commercial se produit sur le poste de l'utilisateur, avec ses licences ; livrer aussi un format d'échange ouvert.

## Limites

- Octave exécute une partie des scripts MATLAB, pas Simulink : un modèle Simulink n'est validé qu'une fois lancé sur le poste.
- Un calcul aux éléments finis fait ici est préliminaire : à refaire sur logiciel validé avant fabrication.

