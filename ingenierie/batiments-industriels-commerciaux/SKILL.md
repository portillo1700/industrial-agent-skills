---
name: batiments-industriels-commerciaux
description: "Conception multidisciplinaire d'un bâtiment industriel, commercial, d'un hangar, d'un centre commercial ou d'une usine : architecture et code, structure (acier, béton, bois), fondations, mécanique du bâtiment (CVC, plomberie, protection incendie), électricité, automatisation du bâtiment, civil et drainage, avec tous les plans, calculs, vérifications et simulations. Déclencheurs : « hangar », « bâtiment industriel », « charpente métallique », « centre commercial », « usine », « mécanique du bâtiment », « CVC », « plomberie », « gicleurs », « plans Revit », « plans AutoCAD mécanique »."
metadata:
  version: "0.9.0"
  famille: "programme"
---

# Bâtiments, usines, hangars, centres commerciaux : toutes disciplines

> **Niveau : cadre de travail.** Ce skill donne la chaîne complète des études et ses contrôles. Il est écrit par l'IA et n'est pas relu par un tiers. Tout livrable sort « Préliminaire — émis pour revue » ; l'ingénieur vérifie et scelle.

## Objet

Bâtiment neuf ou transformation ; toutes disciplines coordonnées.

## Avant de commencer

1. Juridiction et codes : identifier le lieu de l'ouvrage, le code adopté et son édition à la source officielle ; marquer [À VÉRIFIER] ce qui n'a pas été lu.
2. Entreprise, marché et juridiction : ne pas mélanger les données, devises ni codes de juridictions différentes.
3. Données : chercher dans les documents fournis et les outils connectés autorisés avant de demander ; ce qui manque devient une hypothèse numérotée.
4. Fixer les livrables attendus, leur statut et qui doit les vérifier.

## Chaîne des études

1. Programme et classement selon le code du bâtiment applicable.
2. Structure : charges, système porteur, contreventement, portiques, pannes et lisses, assemblages, fondations.
3. Enveloppe : thermique, étanchéité, condensation.
4. Mécanique du bâtiment : charges de chauffage et de climatisation, ventilation, réseaux de gaines et de tuyauterie, plomberie et drainage, protection incendie, désenfumage, énergie.
5. Électricité : charge, distribution, éclairage, alarme incendie, télécommunications.
6. Régulation et automatisation.
7. Coordination : maquette numérique, détection des conflits.
8. Plans par discipline, devis, listes, notes de calcul, simulation énergétique.

## Contrôles obligatoires

- Descente de charges bouclée.
- Charges thermiques par deux méthodes.
- Pertes de charge du réseau le plus défavorisé.
- Conflits entre disciplines relevés avant émission.
- Note de calcul selon `../note-de-calcul/SKILL.md` ; vérification par `../verificateur-independant/SKILL.md` avant remise.

## Formats remis

DXF et PDF, IFC (ouvert dans Revit), tableurs ; le fichier Revit natif se fait sur le poste à partir de l'IFC.

## Limites

- Code de construction de la province ou du pays du projet, édition adoptée [À VÉRIFIER].
- Charges climatiques : valeurs du lieu lues dans le code.

