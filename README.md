# Scikit-Learn: The Pokémon Legendary Quest 🐲

Welcome, trainers! 🛡️

In this quest, we will use the power of machine learning to solve one of the most important questions in the Pokémon world: **Can we predict if a Pokémon is Legendary based on its stats?**

This tutorial is designed for those who have some experience with Python but are looking to get comfortable with the most common tools and workflows in scikit-learn.

### The Dataset

We'll be using a comprehensive Pokémon dataset that includes stats, types, and legendary status for 800 Pokémon.

* **Source**: [Pokémon with stats on Kaggle](https://www.kaggle.com/datasets/abcsds/pokemon)
* **File**: The dataset is included in the `data/` directory as `pokemon.csv`.

### Your Quest: The Notebooks

Follow the notebooks in order to complete your quest from a novice trainer to a Pokémon ML Master!

* **00_Setup_and_Welcome.ipynb**: Set up your environment and make sure all your tools (Poké Balls) are ready.
* **01_Data_Exploration_and_Visualization.ipynb**: Open your Pokédex! We'll use pandas, Matplotlib, and Seaborn to understand our Pokémon data.
* **02_Preprocessing_and_Feature_Engineering.ipynb**: Time for training! We'll prepare our Pokémon data for battle by handling missing values, scaling stats, and encoding types.
* **03_Training_Your_First_Classifier.ipynb**: Your first battle! Train a simple model to make its first predictions.
* **04_Model_Evaluation_and_Metrics.ipynb**: Review your battle strategy. Learn how to properly evaluate your model using accuracy, confusion matrices, precision, and recall.
* **05_Diving_Deeper_with_More_Models.ipynb**: Expand your team! Train and compare more powerful models like Support Vector Machines and Random Forests.
* **06_Unsupervised_Learning_Clustering.ipynb**: Discover hidden patterns. Use clustering to see if we can find natural groups of Pokémon without looking at their Legendary status.
* **07_Building_Pipelines_and_Tuning_Hyperparameters.ipynb**: Become a champion! Learn the pro-level techniques of building robust `Pipelines` and using `GridSearchCV` to find the ultimate model.

### Getting Started

1.  **Navigate to this project folder in your terminal.**

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Launch Jupyter Lab:**
    ```bash
    jupyter lab
    ```

Now you can open the `notebooks` directory and start your quest!
**Note:** Each notebook is self-contained and loads preprocessed data and transformers as needed. You do not need to manually pass variables between notebooks; simply run the first cell in each notebook to load the required data for that step.
