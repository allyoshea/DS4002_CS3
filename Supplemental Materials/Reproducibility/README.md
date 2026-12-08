## Instructions for reproducing the case study
#### Step 1: Set Up the Dataset

1. Navigate to the **Data_Link** provided in the `data/` folder of this repository.
2. Open the linked Google Drive folder containing the marine organism image dataset.
3. Download the `MarineClassification` folder as a zip file. Unzip the file by double clicking it and store it in a convenient location on your laptop. You will need this path!

#### Step 2: Open the Repo in VSCode

1. Navigate to the GitHub repository home page `https://github.com/allyoshea/DS4002_CS3` and fork the repo
2. On your forked repo click the green **Code** button. Copy the HTTPS URL:

3. Open the Terminal application on your computer.

4. Navigate to the location where you want to save the project, such as your Desktop:

   ```bash
   cd ~/Desktop
   ```

5. Clone the repository:

   ```bash
   git clone *Forked Repo link*
   ```

6. Navigate into the project folder and ensure the contents are there:

   ```bash
   cd DS4002_CS3
   ```

7. Open the `DS4002_CS3` folder in Visual Studio Code or another compatible coding environment.

#### Step 3. Set up Virtual Python Environment 

The project uses Python 3.12 and several Python libraries to run the notebooks. Follow these steps to create a virtual environment and install the required dependencies.

1. In VS Code, open **Terminal → New Terminal**. Enter each of the following commands in the terminal. If you are using a Mac, follow the commands outside parentheses. If you are using Windows, follow the commands in parentheses.
2. 
3.  Check whether Python 3.12 is installed:

   ```bash
   python3.12 --version
   ```

   ```bash
   (py -3.12 --version)
   ```

3. If Python 3.12 is not installed, install it using Homebrew:

   ```bash
   brew install python@3.12
   ```
     ```bash
   (winget install Python.Python.3.12)
   ```

4. From the root directory of the cloned repository, create a virtual environment:

   ```bash
   python3.12 -m venv .venv
   ```
   
   ```bash
   (py -3.12 -m venv .venv)
   ```


5. Activate the virtual environment:

   ```bash
   source .venv/bin/activate
   ```
     ```bash
   (.venv\Scripts\Activate.ps1)
   ```

6. Upgrade pip:

   ```bash
   python -m pip install --upgrade pip
   ```
     ```bash
   (python -m pip install --upgrade pip)
   ```

7. Install the required Python libraries:

   ```bash
   python -m pip install tensorflow==2.18.1 tensorflow-metal==1.2.0
   ```
     ```bash
   (python -m pip install tensorflow==2.18.1)
   ```
     ```bash
   python -m pip install numpy pandas matplotlib scikit-learn seaborn jupyter ipykernel pillow
   ```
      ```bash
   (python -m pip install numpy pandas matplotlib scikit-learn seaborn jupyter ipykernel pillow)
   ```
   *Note: The `tensorflow-metal` package enables GPU acceleration on Macs with Apple Silicon.*

8. In VS Code, open the Command Palette (`Cmd + Shift + P`), search for **Python: Select Interpreter**, and choose the Python interpreter located at `.venv/bin/python`.

9. Open the Jupyter notebook. Select the kernel in the upper-right corner and choose the `.venv` Python environment.

10. Ensure `.venv/` is included in your `.gitignore` file so that the virtual environment is not uploaded to GitHub.

### Step 4. Run the EDA notebook 

1. Open the `01_EDA.ipynb` notebook.
2. Update `DATA_DIR` to the local path of your downloaded `MarineClassification` folder
4. Change the `BASE_DIR` to match the local path to your cloned github repo 

### Step 5. Run the CNN notebook 

1. Open the `02_CNN_Models.ipynb` notebook.
2. Change `ORIGIN_DIR` to match the local path to your cloned github repo 
3. Change the `DATA_DIR` to point directly to the local path to your downloaded your data to

### Step 6. Compare
1. Compare your figures and tables to the figures and tables stored in `DS4002_CS3/Supplemental Materials/Reproducibility/Expected_Outputs`
2. The folders and file names should align with the folders of your in your `DS4002_CS3/Outputs` folder that populate after running the model.
3. NOTE: All EDA graphs should be identical. Model-specific results in the MobileNetV2, CNNBaseline, Model_Comparison_Figures folders, including accuracy metrics and evaluation plots, may vary slightly depending on training and model performance.

### Step 7. Evaluate Results
1. Review the overall test accuracy of MobileNetV2 and the baseline CNN.
2. Determine whether MobileNetV2 or the baseline CNN achieved the target test accuracy of 80%.
3. At the end of the notebook, add a code comment stating whether the 80% accuracy goal was achieved.
4. Briefly reflect on how the two models performed relative to one another and which model performed better.
5. Add any additional references to the bottom of the references in the README.md for the overall repo if used.
### Step 8. Push changes to github 
1. After reviewing results and adding any references to readme and adding whether or not the 80% goal was met in VSCode terminal write :
   `git add .`
   `git commit -m "run case study"`
   `git push origin main`
2. Now all of your changes will be in your forked github repo and you can submit the link to canvas. 
