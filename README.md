# Marine Organism Classification 
## A case study on classifying marine organisms (DS 4002)
<img width="2752" height="1536" alt="image" src="https://github.com/user-attachments/assets/623b4f4c-923c-4331-84d8-e8439ceb3785" />

This repository contains the instructions for developing and running a MobileNetV2 CNN transfer-learning model and simple CNN model with images to classify unseen marine organism images. 

## Contents of the Repository
### Hook, Rubric, and Reproducibility Documents
- The hook document describing the case study is located here: https://github.com/allyoshea/DS4002_CS3/blob/main/CS3_Hook.pdf 
- The rubric, located here: https://github.com/allyoshea/DS4002_CS3/blob/main/CS3_Rubric.pdf describes the format, submission, and final deliverable requirements of this assignment.
- The reproducibility instructions are located here: https://github.com/allyoshea/DS4002_CS3/tree/main/Supplemental%20Materials/Reproducibility  

**All files should be consulted whilst completing the case study so that all requirements are achieved, and they are for your own help!**

### Software and Platform

- **IDE**: Visual Studio Code (VS Code)
- **OS**: Windows 11 or Mac OS 15.1.1 (Sequoia)
- **Terminal**: VS Code Integrated Terminal or Windows PowerShell
- **Programming Language**: Python
- **Version Control / Repository**: GitHub
- **Data Storage**: Google Drive
  
#### Add-On Packages and Libraries

The project uses the following Python packages:
- TensorFlow 2.18.1
- TensorFlow Metal 1.2.0
- pandas 2.2.2
- matplotlib 3.8.4
- numpy 1.26.4
- seaborn  0.13.2
- scikit-learn 1.9.1
- ipykernel 7.4.0
- pillow 13.0.0
 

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
        │   ├── CNNBaseline
        │   ├── EDA
        │   ├── MobileNetV2
        │   ├── Model_Comparison_Figures
        │   └── class_names.json
        └── README.md
```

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
OCEANS 2019 - Marseille, IEEE, June 2019, pp. 1–5. doi: 10.1109/oceanse.2019.8867190.\
[2] “iNaturalist,” iNaturalist. Accessed: Nov. 04, 2026. [Online]. Available: https://www.inaturalist.org  
[3]“The biodiversity of coral reefs: a conversation with Professor Catherine McFadden,” KAUST. Accessed: Dec. 06, 2026. [Online]. Available: https://www.kaust.edu.sa/en/news/the-biodiversity-of-coral-reefs--a-conversation-with-professor-catherine-mcfadden  
[4] “Coral reef ecosystems | National Oceanic and Atmospheric Administration.” Accessed: Dec. 06, 2026. [Online]. Available: https://www.noaa.gov/education/resource-collections/marine-life/coral-reef-ecosystems


