---
name: carrieres-et-granulats
description: "Exploitation de carrières de A à Z : étude de faisabilité, calcul des réserves, modèle de gisement, plans d'exploitation et phasage, forage-minage, dimensionnement de l'installation de traitement (concassage, criblage, lavage), choix des équipements, bilan matière et simulation de type AggFlow, plan de masse, cubatures, remise en état. Déclencheurs : « carrière », « réserves », « gisement », « plan d'exploitation », « installation de concassage », « criblage », « AggFlow », « plan de masse », « granulats »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Carrières : faisabilité, réserves, exploitation, traitement

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Carrière de roche massive ou de sable et gravier ; installation fixe ou mobile.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Faisabilité : marché, qualité de la roche, accès, autorisations, investissement, coût à la tonne.
2. Géologie : sondages, coupes, modèle de blocs ou surfaces, qualité (essais sur granulats).
3. Réserves : volumes par surfaces ou blocs, découverture, taux de récupération, tonnage, durée de vie.
4. Exploitation : gradins, pentes, pistes, phasage annuel, plan de tir, flotte de chargement et de transport.
5. Traitement : courbe d'alimentation, étages de concassage, réglages, cribles (surface, coupures), charges circulantes, stocks ; bilan matière par flux.
6. Simulation de l'installation : modèle de flux par produits de concasseur et efficacités de crible ; comparaison de variantes.
7. Choix des équipements : concasseurs, cribles, convoyeurs, alimentateurs, dépoussiérage, pièces d'usure.
8. Plan de masse : implantation, circulations, stocks, eaux, bruit et poussières.
9. Économie : investissement, coût d'exploitation, sensibilité.

## Contrôles obligatoires

- Le bilan matière boucle à chaque nœud.
- Réserves : deux méthodes de volume.
- Capacité de chaque machine supérieure au flux, charge circulante comprise.
- Courbes de produits : données du fabricant pour le réglage retenu.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

XLSX (bilan matière, réserves), DXF et PDF (plans, phasage, plan de masse), tableau de flux à saisir dans AggFlow ou un autre simulateur (le fichier natif se fait sur le poste).

## Fichiers natifs

Le fichier natif du logiciel commercial se produit sur le poste de l'utilisateur, avec ses licences ; livrer aussi un format d'échange ouvert.

## Limites

- AggFlow et les simulateurs de fabricants sont des logiciels commerciaux : je prépare les données et un modèle de flux équivalent en Python, et je compare.
- Déclaration de ressources et réserves au sens réglementaire : personne qualifiée requise.

