---
name: cao-plans-tous-logiciels
description: "Produire les plans et modèles de toutes les disciplines dans les formats des logiciels du métier : AutoCAD (électrique, mécanique, mécanique du bâtiment, civil), SolidWorks et CATIA (pièces et assemblages), Revit (électrique, mécanique), avec cartouche, calques, nomenclature et contrôle. Déclencheurs : « plan AutoCAD », « dessine la pièce », « SolidWorks », « CATIA », « Revit », « DWG », « DXF », « STEP », « mise en plan », « isométrique », « schéma »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# CAO et plans : AutoCAD, SolidWorks, CATIA, Revit

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Plans 2D, modèles 3D, maquettes numériques, schémas.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Choisir le format : DXF pour AutoCAD, STEP pour SolidWorks et CATIA, IFC pour Revit.
2. Modèle paramétrique en script (cadquery, ezdxf, ifcopenshell) ; cotes fonctionnelles en tête.
3. Mise en plan : vues, coupes, cotation, tolérances, cartouche, nomenclature.
4. Relecture du fichier écrit et PDF à l'échelle.
5. Macros SolidWorks ou CATIA en texte, à relire et lancer sur une copie.
6. Contrôle : calques, unités, échelle, cotes forcées, cartouche complet.

## Contrôles obligatoires

- Masse et volume du modèle contre calcul.
- Cotes relues sur le fichier écrit.
- Aucun objet hors du cadre.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

DXF, DWG par conversion sur le poste, STEP, IGES, STL, IFC, PDF.

## Fichiers natifs

Le fichier natif du logiciel commercial se produit sur le poste de l'utilisateur, avec ses licences ; livrer aussi un format d'échange ouvert.

## Limites

- Les fichiers natifs (.sldprt, .CATPart, .rvt, .dwg) ne s'écrivent pas ici : ils se créent sur le poste à partir du format d'échange.
- L'ouverture dans chaque logiciel reste à vérifier au premier usage.

