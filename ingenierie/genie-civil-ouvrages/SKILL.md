---
name: genie-civil-ouvrages
description: "Génie civil toutes disciplines : massifs d'équipements et d'usine (statique et vibratoire), ponts, routes, pistes d'accès de parc éolien, plateformes, terrassements et cubatures, plan topographique, drainage, géotechnique. Déclencheurs : « massif », « fondation de machine », « pont », « route », « piste d'accès », « plateforme de grue », « cubature », « vide de fouille », « plan topo », « drainage »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Génie civil : massifs, ponts, routes, pistes, terrassements

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Ouvrages en béton, acier, terre.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Données de sol et de site ; topographie.
2. Massifs : charges statiques et dynamiques, renversement, glissement, portance, modes vertical, glissement-balancement couplé et torsion contre chaque harmonique d'excitation, vitesse au palier, ferraillage, ancrages ; massif de plus d'environ 1 m d'épaisseur : **contrôle thermique du béton de masse** (chaleur d'hydratation, écart cœur-surface, liant et mise en place) à prévoir avec le fournisseur de béton [À VÉRIFIER dans CSA A23.1, édition adoptée, article sur le béton de masse ].
3. Ponts : charges routières, tablier, appuis, culées, hydraulique du franchissement.
4. Routes et pistes : tracé, profil, structure de chaussée, portance, rayons pour convois exceptionnels, drainage.
5. Terrassements : cubatures par deux chemins, mouvement des terres.
6. Plans : topographique, implantation, coffrage, ferraillage, profils.

## Contrôles obligatoires

- Fréquence propre du massif éloignée de l'excitation.
- Volumes par deux méthodes.
- Portance vérifiée pour l'essieu le plus chargé.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

DXF et PDF, LandXML, tableurs, IFC.

## Limites

- Codes de la juridiction du projet [À VÉRIFIER].
- Limites de propriété : arpenteur-géomètre.

