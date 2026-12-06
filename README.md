# Marine Organism Classification 
<img width="2752" height="1536" alt="image" src="https://github.com/user-attachments/assets/623b4f4c-923c-4331-84d8-e8439ceb3785" />

## A case study on classifying marine organisms (DS 4002)
This repository contains the instructions for developing and running a MobileNetV2 CNN transfer-learning model and simple CNN model with images to classify unseen marine organism images. 

## Contents of the Repository
### Software and Platform

- **IDE**: Visual Studio Code (VS Code)
- **OS**: Windows 11 or Mac OS 15.1.1 (Sequoia)
- **Terminal**: VS Code Integrated Terminal or Windows PowerShell
- **Programming Language**: Python
- **Version Control / Repository**: GitHub
- **Data Storage**: Google Drive
  
#### Add-On Packages and Libraries

The project uses the following Python packages:
- pandas 2.2.2
- matplotlib 3.8.4
- numpy 1.26.4
- seaborn  0.13.2
- tensorflow 2.21.0
- scikit-learn 1.9.1
- pillow 13.0.0
See `requirements.txt` for the complete list of required packages.
 

### Map of the Documentation

The repository is organized as follows:
```text
DS4002_CS3/
├── CS3_Hook.pdf
├── CS3_Rubric.pdf
├── Data
│   ├── Data_Link
│   └── README.md
├── LICENSE
├── Outputs
├── README.md
├── Scripts
│   ├── 01_EDA.ipynb
│   └── 02_CNN_Models.ipynb
└── Supplemental Materials
    ├── Diversity of Wildlife in Coral Reef Ecosystems.pdf
    ├── Real-time_Marine_Animal_Images_Classification_by_Embedded_System_Based_on_Mobilenet_and_Transfer_Learning.pdf
    └── Reproducibility
        ├── Expected_Outputs
        │   ├── CNNBase
        │   ├── EDA
        │   ├── MobileNetV2
        │   ├── ModelComparison
        │   └── class_names.json
        └── README.md
```
**Folder and File Descriptions**

- `data/` — Contains the link to the Google Drive image dataset used to train, validate, and test the marine organism classification models.
    - `Data Link`: Provides access to the Google Drive image dataset, which contains images already split into training, validation, and test sets.
    - `README.md`: Provides additional documentation and instructions for accessing and using the dataset.

- `output/` — Contains figures generated during exploratory data analysis (EDA), model training, and model evaluation.
    - `EDA plots/`: Contains visualizations of dataset characteristics, including image availability, aspect ratios, heights, and resolutions.
       -  `01_observation_availability.png` - distribution of available image observations across organism categories
       -  `02_original_image_aspect_ratios.png` - Distribution of original image aspect ratios.
       -  `02_original_image_heights.png` -  Distribution of original image heights. 
       -  `02_original_image_resolutions.png` - Distribution of original image resolutions
  - `MobileNetV2/`: Contains visualizations evaluating MobileNetV2 performance, including misclassified images, F1 scores, confusion matrices, precision, and recall.
      - `03_misclassified_images.png` - Examples of test images incorrectly classified by MobileNetV2.
      - `04_f1_score_by_organism.png` - F1 scores for each marine organism category.
      - `05_confusion_matrix_original.png` - Confusion matrix showing the model's original test predictions
      - `06_precision_vs_recall.png` - Comparison of precision and recall across organism categories.
      - `07_precision_by_organism.png` - Precision scores for each marine organism category.
      - `08_confusion_matrix.png` - Confusion matrix showing the model's final test classification results
  - `CNN/`: Contains visualizations of the baseline CNN model's training accuracy and confusion matrix.
      - `09_cnn_accuracy.png` - Shows baseline CNN training and validation accuracy across epochs. 
      - `10_cnn_confusion_matrix.png` - Displays the baseline CNN test set confusion matrix.
    - `11_organism_precision_comparison.png`- Compares classification precision across organism categories for both models.
    - `12_overall_accuracy_comparison.png`- Compares the overall test accuracy of both classification models.

- `scripts/` — Contains the Jupyter notebooks used to prepare data, train, evaluate, and compare the marine organism classification models.
    - `01_MobileNetV2.ipynb`: Implements the MobileNetV2 transfer learning model, including data preparation, model training, evaluation, and generation of performance visualizations.
    - `02_BaselineModel.ipynb`: Implements a baseline convolutional neural network (CNN) for marine organism classification and evaluates its performance for comparison with MobileNetV2.

- `README.md` — Provides an overview of the project, its organization, software requirements, dataset access instructions, and steps for reproducing the analysis.

- `LICENSE` — Specifies the terms under which the project's code and other covered materials may be used, modified, and distributed.

### Instructions for Reproducing the Results

- See : https://github.com/allyoshea/DS4002_CS3/tree/main/Supplemental%20Materials/Reproducibility 

### High Level Project Workflow

```text
Fork github repo
        ↓
Access Google Drive Dataset
        ↓
Download Dataset onto laptop
        ↓
Clone repo into VSCode
        ↓
Make targeted edits to point to your local storage of repo and data
        ↓
Run EDA notebook
        ↓
Run CNN Models notebook
        ↓
Generate and Save Model Results to repo
        ↓
Review Performance Metrics and Comparative Figures
     ↓
Push changes in repo back to forked github repo

```

**References**
[1] X. Liu, Z. Jia, X. Hou, M. Fu, L. Ma, and Q. Sun, “Real-Time Marine Animal Images
Classification by Embedded System Based on Mobilenet and Transfer Learning,” in
OCEANS 2019 - Marseille, IEEE, June 2019, pp. 1–5. doi: 10.1109/oceanse.2019.8867190.
[2] “iNaturalist,” iNaturalist. Accessed: Nov. 04, 2026. [Online]. Available:
https://www.inaturalist.org/
