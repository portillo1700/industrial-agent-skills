---
name: electricite-distribution-postes-lignes
description: "Conception électrique de réseaux de distribution aériens et souterrains, moyenne tension, structures civiles souterraines, postes (tous métiers) et lignes (tous métiers), schémas unifilaires, électricité du bâtiment industriel, commercial et de hangar, annotation de plans dans Bluebeam. Déclencheurs : « ligne aérienne », « réseau souterrain », « massif de conduits », « chambre de raccordement », « poste de transformation », « unifilaire », « moyenne tension », « chute de tension », « court-circuit », « mise à la terre », « Bluebeam »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Électricité : distribution, moyenne tension, postes et lignes

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Lignes de distribution aériennes (poteaux, haubans, portées, flèches), réseaux souterrains (canalisations, massifs, chambres, puits d'accès), postes MT/BT et HT/MT, lignes MT et HT, installations de bâtiment.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Données : charge, tension, puissance de court-circuit au point de raccordement, tracé, sols, exigences du distributeur.
2. Unifilaire et bilan de puissance.
3. Écoulement de puissance, chute de tension, court-circuit, coordination des protections.
4. Aérien : choix des conducteurs, portées, flèches et tensions mécaniques, classes de poteaux, haubanage, dégagements.
5. Souterrain : capacité thermique des câbles en massif, tirage (tension et pression latérale), rayons de courbure, massifs et chambres (génie civil).
6. Postes : disposition, jeux de barres, transformateurs, appareillage, mise à la terre (tensions de pas et de contact), protection foudre, services auxiliaires, commande-protection, bâtiment et fondations, drainage et rétention d'huile.
7. Lignes : tracé, profil en long, pylônes ou portiques, fondations, isolateurs, câbles de garde, emprise.
8. Bâtiment : distribution, éclairage, force, alarme, mise à la terre, calcul des charges.
9. Plans : unifilaires, implantation, profils, détails, listes de câbles et de matériel ; revue annotée dans Bluebeam.
10. Exploitation et maintenance des postes et des lignes : plan de maintenance (AMDEC, fréquences publiées FIST 4-1B, PRC-005-6), gammes d'essais, cadenassage, arrêts : `../maintenance-industrielle/SKILL.md`.

## Contrôles obligatoires

- Court-circuit et chute de tension par deux chemins (main et outil).
- Flèche à température maximale et sous givre ; dégagements au sol.
- Tension de tirage inférieure à la limite du câble.
- Tensions de pas et de contact sous la limite admissible.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

DXF et PDF, IFC pour les bâtiments, fichiers d'échange pour pandapower / OpenDSS, tableurs de calcul ; annotations Bluebeam décrites en liste (le fichier Bluebeam se fait sur le poste).

## Limites

- Travail pour un donneur d'ordres public : sources publiques seulement (normes publiées du distributeur, codes) ; aucun document interne.
- Québec : Code de construction chapitre V (électricité) et CSA C22.3 pour les réseaux [À VÉRIFIER : éditions adoptées].
- Arc électrique : calcul dans un logiciel validé.

