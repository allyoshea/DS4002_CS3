# Dataset

The marine organism image dataset is hosted on Google Drive. Use the link below to access the full dataset. Same link is provided in the 
`Data/Data_Link`

**[MarineClassification Dataset] https://drive.google.com/drive/folders/1DsGjhxmTpTWYQNel9qXgjyxruBemKffS?usp=drive_link**

## Dataset Structure

The dataset is organized into three folders:

    MarineClassification/
    ├── train/
    ├── val/
    ├── test/
    └── image_metadata.csv
    

Each folder contains images organized into the same 12 marine organism categories:

- Sea Otter
- Humpback Whale
- Orca
- Bottlenose Dolphin
- Parrotfish
- Giant Manta Ray
- Great White Shark
- Giant Kelp
- Ochre Sea Star
- Common Octopus
- Reef-building Coral
- Green Sea Turtle

## Dataset Splits

- **`train/`**: Images used to train the machine learning models. 350 per organism.
- **`val/`**: Images used during training to evaluate model performance and guide model selection. 75 per organism
- **`test/`**: Images reserved for the final evaluation of the models. These images should not be used during training. 75 per organism. 

**Do not modify the existing train, validation, or test splits.** Keeping the same splits allows you to compare model performance consistently.

## Using the Dataset

Click the link to the dataset and download the `MarineClassification/` zip to your laptop before running the project notebooks. Visit https://github.com/allyoshea/DS4002_CS3/tree/main/Supplemental%20Materials/Reproducibility  for clear instructions.

The dataset is not stored directly in this GitHub repository because of its size.
