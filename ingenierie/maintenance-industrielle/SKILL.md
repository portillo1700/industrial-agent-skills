---
name: maintenance-industrielle
description: "Tous les livrables d'ingénierie de maintenance, toutes disciplines : plan de maintenance, AMDEC et criticité, notices, gammes opératoires, préparation d'arrêts programmés, expertises de défaillance, choix technologiques, pièces de rechange, indicateurs — cimenteries, mines et traitement du minerai, raffineries, hydroélectricité, réseau de distribution, postes, lignes MT et HT, éolien. Déclencheurs : « plan de maintenance », « AMDEC », « gamme opératoire », « notice de maintenance », « préparation d'arrêt », « arrêt programmé », « criticité », « expertise de panne », « choix technologique », « pièces de rechange »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Maintenance : plans, AMDEC, gammes, arrêts, expertises

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Équipements mécaniques, électriques, hydrauliques, de procédé et d'instrumentation ; actifs de réseau.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Arborescence des équipements et criticité (sécurité, environnement, production, coût).
2. AMDEC : fonctions, modes de défaillance, causes, effets, détection, cotation, actions.
3. Stratégie par mode de défaillance : conditionnelle, systématique, corrective, modification (logique de maintenance basée sur la fiabilité).
4. Plan de maintenance : tâches, fréquences justifiées, métiers, durées, consignations, pièces.
5. Gammes opératoires : étapes, outillage, couples, jeux, critères d'acceptation, risques et consignation.
6. Notice de maintenance d'un équipement conçu par nous.
7. Préparation d'arrêt : périmètre, lots de travaux, chemin critique, ressources, levage, sécurité, plan de redémarrage, retour d'expérience.
8. Expertise de défaillance : faits, hypothèses, essais, cause racine, recommandations.
9. Choix technologique : critères pondérés, coût du cycle de vie, risques.
10. Pièces de rechange : criticité, délai, stock minimal.
11. Indicateurs : disponibilité, temps moyen entre pannes, coût par tonne ou par MWh.

## Contrôles obligatoires

- Chaque fréquence a une justification (donnée de panne, fabricant, inspection).
- Loi de fiabilité ajustée sur des données réelles quand elles existent.
- Chemin critique de l'arrêt recalculé après chaque ajout de travaux.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

XLSX (AMDEC, plan, liste de pièces), DOCX et PDF (gammes, notices, rapports), MSPDI ou XER (arrêt), imports pour une GMAO en CSV.

## Limites

- Donneur d'ordres public : sources publiques seulement.
- Les intervalles réglementaires (appareils sous pression, levage, électricité) se lisent dans le texte applicable [À VÉRIFIER].

