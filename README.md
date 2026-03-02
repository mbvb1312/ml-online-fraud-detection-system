# Online Fraud Detection System

This project is an **Online Fraud Detection System** that uses machine learning to identify fraudulent financial transactions. It features a data processing pipeline, a trained machine learning model, and an interactive web application built with Streamlit.

## Project Structure

*   **`Project_9.ipynb`**: A comprehensive Jupyter Notebook containing the full code for the project. It is divided into two main sections:
    1.  **Model Building**: Code to load the dataset (`onlinefraud.csv`), clean the data, train a Logistic Regression model within a `scikit-learn` pipeline, and evaluate its performance.
    2.  **Web Application**: Code for a multi-page interactive web app built using `Streamlit`.
*   **`online_fraud_pipeline.pkl`**: The exported, pre-trained `scikit-learn` pipeline model ready for making predictions.
*   **`Project_9.pdf`**: A PDF export of the project notebook/documentation.

## Key Features

### Machine Learning Model
*   **Preprocessing**: Automatically handles numerical features via scaling (`StandardScaler`) and categorical features via one-hot encoding (`OneHotEncoder`).
*   **Algorithm**: Utilizes a balanced `LogisticRegression` model.
*   **High Performance**: Achieves robust accuracy (approx. 94.6%) and high recall (93%) for fraud detection.

### Streamlit Web Application
The application provides a user-friendly interface with the following sections:
1.  **🏠 Home**: High-level system overview and quick metrics.
2.  **📊 Data Analysis**: Interactive charts and data visualizations (using `plotly`) to explore transaction types, amounts, and correlations.
3.  **🎯 Fraud Prediction**: A real-time interface to input live transaction details (Type, Amount, Origin/Destination Balances) and instantly predict whether the transaction and legitimate or fraudulent.
4.  **📈 Model Performance**: Detailed breakdown of the model's precision, recall, and reliability.

## Installation & Usage

1. **Install Dependencies**:
   Ensure you have Python installed. Install the necessary packages via pip:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn streamlit plotly joblib
   ```

2. **Model Training (Optional)**:
   If you wish to retrain the model, you will need the `onlinefraud.csv` dataset in the project directory. Run the 'Model Building' cells in `Project_9.ipynb` to update the `online_fraud_pipeline.pkl` file.

3. **Running the Web App**:
   To run the web interface locally:
   * Copy the Streamlit code sections from `Project_9.ipynb` (under the "Code for Website" markdown) into a new Python file, e.g., `app.py`.
   * Open your terminal/command prompt.
   * Run the following command:
     ```bash
     streamlit run app.py
     ```
   * The app will automatically open in your default web browser.

## Technologies Used
*   **Python**: Core programming language.
*   **Pandas & NumPy**: Data manipulation and numerical operations.
*   **Scikit-Learn**: Machine learning pipeline and modeling.
*   **Streamlit**: Web application framework.
*   **Plotly, Matplotlib, Seaborn**: Data visualization.
