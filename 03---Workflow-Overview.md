# Workflow Overview
[Home](./Home) > [Workflow Overview](./03---Workflow-Overview)

## Workflow Diagram

```mermaid
flowchart TD;
  A[Start] --> B[Authenticate and open Nachet]

  B --> C{Acquire image}
  C -->|Microscope capture| D[Capture image]
  C -->|Upload| E[Upload RGB image]
  D --> F[Image loaded in workspace]
  E --> F[Image loaded in workspace]

  F --> G[Select model pipeline]
  G --> H[Click Classify]
  H --> I[Detection + classification]
  I --> J[Bounding boxes + confidence scores + summary panel]

  J --> K[Review each detection]
  K --> L{Is the result correct?}

  L -->|Yes| M[Quick feedback: click check to confirm]
  L -->|No| N[Open detailed correction form]
  N --> O[Edit seed information and/or adjust bounding box]
  O --> P[Submit correction]

  M --> Q{More detections to review?}
  P --> Q

  Q -->|Yes| K
  Q -->|No| R[Validated results]
  R --> S[End]
```

## Overview

Nachet supports a structured, analyst-validated workflow for seed detection and classification. The system combines automated analysis with human review to ensure accurate and traceable results.

This page describes the typical end-to-end process when using Nachet in a laboratory setting.

## 1. Image Acquisition

Images enter the system in one of two ways:

* Direct capture from a connected microscope
* Upload of an existing RGB image

Once loaded, the image becomes available for analysis in the workspace.

## 2. Model Selection

A default model pipeline is automatically selected.

If necessary, the analyst may choose a different model from the available pipelines. Model selection determines:

* The detection algorithm used
* The classification model applied
* The pipeline version

This ensures traceability of the analysis method.

## 3. Automated Detection and Classification

When the user clicks **Classify**:

1. The system detects seed objects within the image.
2. Each detected seed is classified into a species.
3. Confidence scores are generated.
4. Bounding boxes are drawn over detected seeds.

A summary panel displays:

* The number of seeds detected
* The predicted species distribution

At this stage, results are preliminary and require analyst review.

## 4. Analyst Review

The analyst examines each detection:

* Bounding box placement
* Predicted species
* Confidence score

The system allows the analyst to:

* Confirm correct predictions
* Open the detailed correction form
* Adjust bounding box position and size
* Provide feedback on incorrect classifications

Each detection is reviewed individually.

## 5. Manual Correction

If a prediction is incorrect or incomplete, the analyst may:

* Modify species information
* Indicate what was incorrect
* Resize or reposition bounding boxes

Each correction must be explicitly submitted.

Changes are not saved automatically.

## 6. Final Validation

The workflow is considered complete when:

* All detections have been reviewed
* Required corrections have been submitted
* Predictions have been confirmed

At this point, the results represent a validated analysis supported by both automated inference and expert oversight.

---

# Vue d'ensemble du flux de travail

## Diagramme du flux de travail

```mermaid
flowchart TD
  A[Début] --> B[Authentification et ouverture de Nachet]

  B --> C{Acquisition de l\'image}
  C -->|Capture au microscope| D[Capturer l\'image]
  C -->|Importation| E[Importer une image RGB]
  D --> F[Image chargée dans l\'espace de travail]
  E --> F[Image chargée dans l\'espace de travail]

  F --> G[Sélection du pipeline de modèle]
  G --> H[Cliquer sur Classifier]
  H --> I[Détection + classification]
  I --> J[Boîtes englobantes + scores de confiance + résumé]

  J --> K[Révision de chaque détection]
  K --> L{Résultat correct?}

  L -->|Oui| M[Validation rapide : cliquer sur la coche]
  L -->|Non| N[Ouvrir le formulaire détaillé]
  N --> O[Modifier les informations et/ou ajuster la boîte]
  O --> P[Soumettre la correction]

  M --> Q{Autres détections à réviser?}
  P --> Q

  Q -->|Oui| K
  Q -->|Non| R[Résultats validés]
  R --> S[Fin]
```

## Aperçu

Nachet soutient un flux de travail structuré et validé par un analyste pour la détection et la classification des graines. Le système combine l'analyse automatisée avec la révision humaine afin d'assurer des résultats précis et traçables.

Cette page décrit le processus typique d'utilisation de Nachet dans un contexte de laboratoire.

## 1. Acquisition des images

Les images peuvent être ajoutées au système de deux façons :

* Capture directe à partir d'un microscope connecté
* Importation d'une image RGB existante

Une fois chargée, l'image est disponible pour analyse dans l'espace de travail.

## 2. Sélection du modèle

Un pipeline de modèle est sélectionné automatiquement par défaut.

Au besoin, l'analyste peut choisir un autre modèle parmi ceux disponibles. Le choix du modèle détermine :

* L'algorithme de détection utilisé
* Le modèle de classification appliqué
* La version du pipeline

Cela permet d'assurer la traçabilité de la méthode d'analyse.

## 3. Détection et classification automatisées

Lorsque l'utilisateur clique sur **Classifier** :

1. Le système détecte les objets graines dans l'image.
2. Chaque graine détectée est classifiée selon une espèce.
3. Des scores de confiance sont générés.
4. Des boîtes englobantes sont affichées sur l'image.

Un panneau résumé indique :

* Le nombre de graines détectées
* La distribution des espèces prédites

À cette étape, les résultats sont préliminaires et doivent être validés.

## 4. Révision par l'analyste

L'analyste examine chaque détection :

* Position de la boîte englobante
* Espèce prédite
* Score de confiance

Le système permet :

* De confirmer une prédiction
* D'ouvrir le formulaire de correction détaillé
* D'ajuster la position et la taille des boîtes
* De fournir une rétroaction sur une classification incorrecte

Chaque détection est révisée individuellement.

## 5. Correction manuelle

Si une prédiction est incorrecte ou incomplète, l'analyste peut :

* Modifier l'espèce associée
* Indiquer ce qui était incorrect
* Ajuster la boîte englobante

Chaque correction doit être soumise explicitement.

Les modifications ne sont pas enregistrées automatiquement.

## 6. Validation finale

Le flux de travail est considéré comme complété lorsque :

* Toutes les détections ont été révisées
* Les corrections nécessaires ont été soumises
* Les prédictions ont été confirmées

Les résultats représentent alors une analyse validée combinant inférence automatisée et expertise humaine.

## 7. Traçabilité

Pour chaque image analysée, le système conserve :

* Le pipeline de modèle utilisé
* Les prédictions générées
* Les corrections effectuées par l'analyste

Cela permet d'assurer la reproductibilité et l'auditabilité des analyses.

---

**Previous:** [User Guide](./02---User-Guide.md)
<!-- **Next:** [FAQ](./04---FAQ.md) -->