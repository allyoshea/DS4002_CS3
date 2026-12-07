## Instructions for reproducing the case study
#### Step 1: Set Up the Dataset

1. Navigate to the **Data Link** provided in the `data/` folder of this repository.
2. Open the linked Google Drive folder containing the marine organism image dataset.
3. Download the `MarineClassification` folder as a zip file. Unzip the file by double clicking it and store it in a convenient location on your laptop.

#### Step 2: Open the Repo in VSCode or Your Favorite GUI

1. Navigate to the GitHub repository and fork the repo
2. On your forked repo click the green **Code** button. Copy the HTTPS URL:

   ```text
   https://github.com/allyoshea/DS4002_CS3.git
   ```

3. Open the Terminal application on your computer.

4. Navigate to the location where you want to save the project, such as your Desktop:

   ```bash
   cd ~/Desktop
   ```

5. Clone the repository:

   ```bash
   git clone https://github.com/allyoshea/DS4002_CS3.git
   ```

6. Navigate into the project folder and ensure the contents are there:

   ```bash
   cd DS4002_CS3
   ```

7. Open the `DS4002_Project2` folder in Visual Studio Code or another compatible coding environment.

#### Step 3. Set up Virtual Python Environment 

The project uses Python 3.12 and several Python libraries to run the notebooks. Follow these steps to create a virtual environment and install the required dependencies.

1. Check whether Python 3.12 is installed:

   ```bash
   python3.12 --version
   ```

2. If Python 3.12 is not installed, install it using Homebrew:

   ```bash
   brew install python@3.12
   ```

3. From the root directory of the cloned repository, create a virtual environment:

   ```bash
   python3.12 -m venv .venv
   ```

4. Activate the virtual environment:

   ```bash
   source .venv/bin/activate
   ```

5. Upgrade pip:

   ```bash
   python -m pip install --upgrade pip
   ```

6. Install the required Python libraries:

   ```bash
   python -m pip install tensorflow==2.18.1 tensorflow-metal==1.2.0
   python -m pip install numpy pandas matplotlib scikit-learn seaborn jupyter ipykernel pillow
   ```

   *Note: The `tensorflow-metal` package enables GPU acceleration on Macs with Apple Silicon.*

7. In VS Code, open the Command Palette (`Cmd + Shift + P`), search for **Python: Select Interpreter**, and choose the Python interpreter located at `.venv/bin/python`.

8. Open the Jupyter notebook. Select the kernel in the upper-right corner and choose the `.venv` Python environment.

9. Ensure `.venv/` is included in your `.gitignore` file so that the virtual environment is not uploaded to GitHub.

### Step 4. Run the EDA notebook 

1. Open the `01_EDA.ipynb` notebook.
2. Change the `DATA_DIR` to point directly to the local path to your downloaded your data to
3. Change the `BASE_DIR` to match the local path to your cloned github repo 

### Step 5. Run the EDA notebook 

1. Open the `02_CNN_Models.ipynb` notebook.
2. Change `ORIGIN_DIR` to match the local path to your cloned github repo 
3. Change the `DATA_DIR` to point directly to the local path to your downloaded your data to

### Step 6. Compare
1. Compare your figures and tables to the figures and tables stored in ` 


The `scripts/` directory contains two Jupyter notebooks:

- `01_MobileNetV2.ipynb`: Implements the MobileNetV2 transfer learning model.
- `02_BaselineModel.ipynb`: Implements the baseline convolutional neural network (CNN) for comparison.

For each notebook:

1. Navigate to the `scripts/` directory in this GitHub repository.
2. Open the `01_MobileNetV2.ipynb` file and select **Open in Colab** (or download the notebook and upload it directly to [Google Colab](https://colab.research.google.com/)).
3. Connect your Google account and authorize Google Drive access when prompted.
4. Update the Google Drive folder path in the notebook, if necessary, to point to your copied dataset.
5. Run all notebook cells in order by selecting **Runtime → Run all**.

Repeat these steps for the second notebook.

#### Step 3: Generate and Review the Results

Both notebooks train and evaluate their respective classification models using the same dataset. The notebooks generate visualizations and evaluation metrics to assess model performance, including accuracy, confusion matrices, precision, recall, and F1 scores.

Generated figures and model results are automatically saved to the designated project folders in your Google Drive. The `output/` directory in this repository contains the figures generated for our final analysis and they should match the figures that are outputted into your google drive.

The comparative visualizations evaluate MobileNetV2 performance against the baseline CNN using overall test accuracy and organism-level precision.
