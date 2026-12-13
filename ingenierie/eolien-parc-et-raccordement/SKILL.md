---
name: eolien-parc-et-raccordement
description: "Toutes les disciplines d'un projet éolien : gisement, implantation et optimisation du parc, sillages, production, raccordement et intégration au réseau, réseau collecteur, poste, génie civil (fondations, pistes d'accès, plateformes de grue), acoustique, exploitation. Déclencheurs : « parc éolien », « emplacement des éoliennes », « optimisation du parc », « sillage », « productible », « intégration au réseau », « réseau collecteur », « piste d'accès », « fondation d'éolienne »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Énergie éolienne : parc, implantation, raccordement

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Parc terrestre : éoliennes, mâts de mesure, réseau collecteur MT, poste élévateur, ligne de raccordement, chemins et plateformes.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Gisement : données de vent, corrélation long terme, rose des vents, distribution de Weibull, cisaillement.
2. Contraintes d'implantation : reculs, bruit, ombres, milieux sensibles, pentes, accès.
3. Implantation : modèle de sillage, optimisation des positions sous contraintes, production nette et pertes.
4. Choix de la machine : classe de vent, courbe de puissance, hauteur de moyeu.
5. Raccordement : réseau collecteur (sections, pertes), poste, étude d'écoulement de puissance, court-circuit, tenue aux creux de tension, réactif, qualité de l'onde, exigences du transporteur.
6. Génie civil : fondations, pistes (rayons, pentes, portance), plateformes de grue, drainage ; **traversées de cours d'eau et ponceaux réglementaires** (RADF en forêt publique, REAFIE, RAMHHS, MPO) (débit, diamètre, autorisations, périodes de travaux).
7. Énergie et économie : productible P50 / P90, coût actualisé de l'énergie.
8. Exploitation : disponibilité, maintenance, suivi de performance.

## Contrôles obligatoires

- Production brute contre nette : détailler chaque perte.
- Sillage : comparer deux modèles.
- Incertitude : P50 et P90 séparés.
- Portance des pistes pour le convoi le plus lourd.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

Tableurs, scripts Python (optimisation sous contraintes), fichiers SIG (GeoJSON, shapefile, KML), DXF du plan de masse, fichiers d'échange réseau.

## Limites

- Les exigences de raccordement sont celles du transporteur du lieu : lire le texte public en vigueur [À VÉRIFIER].
- Courbes de puissance : données du fabricant seulement.

