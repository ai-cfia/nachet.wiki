# User Guide
[Home](./Home) > [User Documentation](./02---User-Guide)

## 1. Accessing Nachet

Users must authenticate to access the application.

After logging in, users are presented with the main interface where images can be captured or uploaded and analyzed.

![Main Interface Screenshot](./images/main-tab-en.png)

---

## 2. Capturing or Uploading Images

At the top of the page, a toggle switch allows users to choose between:

* **Microscope Capture**
* **Image Upload**

### Microscope Capture

![Menu bar capture mode](./images/menu-bar-capture-en.png)

Used when the microscope is connected to the system. Images are captured directly within the interface.

### Image Upload

![Menu bar upload mode](./images/menu-bar-upload-en.png)

Used to upload existing RGB images from a local device.

![Upload modal](./images/upload-en.png)

After capture or upload, the image is loaded into the analysis workspace.

![Main interface with loaded image](./images/image-loaded-en.png)

---

## 3. Selecting a Model Pipeline

A default model pipeline is automatically selected.

To choose a different pipeline:

1. Click the **Model** button.

    ![Model selection button](./images/model-button.png)
2. Select from the list of available models.

    ![Model selection modal](./images/model-selection-en.png)
3. Confirm selection.

Multiple detection and classification pipelines may be available depending on the deployment.

---

## 4. Running Inference

Once an image is loaded and a model is selected:

1. Run inference using the available action button.

    ![Classify button](./images/classify-button-en.png)
2. The system detects seed objects.
3. Each detected seed is classified.
4. Predictions are displayed with confidence scores.

Detected seeds appear as bounding boxes overlaid on the image.
A box in the lower right of the interface shows a summary of the number of seeds detected and their predicted species.

![Inference results](./images/inference-en.png)

## 5. Reviewing and Correcting Results

Hovering over a bounding box gives it a highlight and shows a button to change its layer in case of overlap.

![Hovering over a bounding box](./images/highlight.png)

Clicking that button adds a label to each box with its layer number.

![Layer edit mode](./images/layer-edit.png)

### Quick Feedback

When a bounding box is clicked:

* The quick feedback form appears.
* Clicking the check icon confirms the prediction.
* Clicking the "X" opens the in-depth correction form.

![Quick feedback form](./images/feedback.png)

The checkmark icon confirms the prediction, while the "X" opens a more detailed correction form.

### In-Depth Correction

Within the detailed feedback form:

* Users can update seed information.
* Specify what was incorrect about the prediction.
* The bounding box can be resized or repositioned.
* The blue edit icon enables bounding box adjustment.

Each correction must be explicitly submitted.

Changes are not saved automatically.

![In-depth correction form](./images/feedback-form-en.png)

## 6. Saving Results

Corrections must be confirmed individually.

Users must either:

* Click the check icon in the quick feedback form, or
* Submit changes from the in-depth form

## 7. Directory Tab

A **Directory** tab is visible in the top right of the interface.

At this time, it provides no functionality but is planned to be used for browsing and searching past results.

## 8. Best Practices

* Review all detections before finalizing results.
* Pay attention to low-confidence predictions.
* Use bounding box adjustment when detections are misaligned.
* Confirm each correction to ensure it is saved.

---

# Guide de l’utilisateur

## 1. Accéder à Nachet

Les utilisateurs doivent s’authentifier pour accéder à l’application.

Après la connexion, l’interface principale s’affiche. Les utilisateurs peuvent y capturer ou importer des images afin de les analyser.

![Capture d’écran de l’interface principale](./images/main-tab-fr.png)

## 2. Capturer ou importer des images

En haut de la page, un interrupteur permet de choisir entre :

* **Capture au microscope**
* **Importation d’image**

### Capture au microscope

![Barre de menu en mode capture](./images/menu-bar-capture-fr.png)

À utiliser lorsque le microscope est connecté au système. Les images sont capturées directement dans l’interface.

### Importation d’image

![Barre de menu en mode importation](./images/menu-bar-upload-fr.png)

Permet d’importer des images RGB existantes à partir d’un appareil local.

![Importation d’image](./images/upload-fr.png)

Après la capture ou l’importation, l’image est chargée dans l’espace d’analyse.

![Interface avec image chargée](./images/image-loaded-fr.png)

## 3. Sélectionner un pipeline de modèle

Un pipeline de modèle par défaut est sélectionné automatiquement.

Pour choisir un autre pipeline :

1. Cliquer sur le bouton **Modèle**.

   ![Bouton de sélection du modèle](./images/model-button.png)
2. Sélectionner un modèle dans la liste disponible.

   ![Menu de sélection du modèle](./images/model-selection-fr.png)
3. Confirmer la sélection.

Selon le déploiement, plusieurs pipelines de détection et de classification peuvent être disponibles.

## 4. Lancer l’inférence

Une fois l’image chargée et le modèle sélectionné :

1. Cliquer sur le bouton **Classifier** (ou l’équivalent affiché dans l’interface).

   ![Bouton de classification](./images/classify-button-fr.png)
2. Le système détecte les objets graines.
3. Chaque graine détectée est classifiée.
4. Les prédictions sont affichées avec des scores de confiance.

Les graines détectées apparaissent sous forme de boîtes englobantes superposées à l’image.
Une boîte en bas à droite de l’interface affiche un résumé du nombre de graines détectées et de leurs espèces prédites.

![Résultats d’inférence](./images/inference-fr.png)

## 5. Réviser et corriger les résultats

Survoler une boîte englobante la met en surbrillance et affiche un bouton permettant de modifier son calque en cas de chevauchement.

![Survol d’une boîte](./images/highlight.png)

Cliquer sur ce bouton ajoute une étiquette indiquant le numéro de calque pour chaque boîte.

![Mode édition de calque](./images/layer-edit.png)

### Validation rapide

Lorsqu’une boîte englobante est sélectionnée :

* Le formulaire de rétroaction rapide s’affiche.
* Cliquer sur l’icône de coche confirme la prédiction.
* Cliquer sur le « X » ouvre le formulaire de rétroaction détaillée.

![Rétroaction rapide](./images/feedback.png)

### Rétroaction détaillée

Dans le formulaire détaillé :

* L’utilisateur peut modifier les informations sur la graine.
* Indiquer ce qui était incorrect dans la prédiction.
* Redimensionner ou repositionner la boîte englobante.
* Utiliser l’icône bleue pour activer l’ajustement de la boîte.

Chaque correction doit être soumise explicitement.

Les modifications ne sont pas enregistrées automatiquement.

![Formulaire de rétroaction détaillée](./images/feedback-form-fr.png)

## 6. Enregistrer les résultats

Les corrections doivent être confirmées individuellement.

L’utilisateur doit soit :

* Cliquer sur l’icône de coche dans le formulaire rapide, ou
* Soumettre les modifications à partir du formulaire détaillé

## 7. Onglet Répertoires

Un onglet **Répertoires** est visible en haut à droite de l’interface.

Pour le moment, il n’offre aucune fonctionnalité, mais il est prévu qu’il serve à parcourir et rechercher des résultats antérieurs.

## 8. Bonnes pratiques

* Réviser toutes les détections avant de finaliser les résultats.
* Porter attention aux prédictions à faible confiance.
* Ajuster les boîtes englobantes lorsque les détections sont mal alignées.
* Confirmer chaque correction afin de s’assurer qu’elle est enregistrée.

---

**Next:** [Workflow Overview](./03---Workflow-Overview.md)
**Previous:** [What is Nachet?](./01---What-Is-Nachet.md)