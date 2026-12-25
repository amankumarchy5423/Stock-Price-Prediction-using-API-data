# Stock Price Prediction – Automated MLOps Pipeline

An end-to-end Machine Learning and MLOps project designed to automate financial market data collection, preprocessing, model development, experiment tracking and stock price prediction.

The project integrates data engineering and MLOps tools to establish a structured and reproducible machine learning workflow.

## Project Overview

Stock market data is continuously changing, making automated data collection and reliable processing important for developing prediction systems.

This project uses financial market data obtained through the IBM API and builds an automated pipeline for data ingestion, storage, preprocessing, feature engineering and machine learning experimentation.

Apache Airflow manages workflow orchestration, MongoDB Atlas stores collected data, DVC supports data versioning, and MLflow tracks machine learning experiments.

## Key Features

- **Automated Data Ingestion:** Collects financial market data using the IBM API.
- **Workflow Orchestration:** Uses Apache Airflow to automate and schedule pipeline tasks.
- **Data Storage:** Stores collected market data using MongoDB Atlas.
- **Data Preprocessing:** Performs data cleaning, transformation and feature engineering using Pandas.
- **Data Versioning:** Uses DVC to manage and track dataset versions.
- **Experiment Tracking:** Integrates MLflow to track machine learning experiments and evaluation results.
- **Containerization:** Uses Docker to package application components and manage dependencies.
- **Cloud Integration:** Uses AWS as part of the deployment and infrastructure environment.

## System Architecture

The project follows a modular pipeline architecture:

```text
          IBM Financial Market API
                    |
                    v
             Data Ingestion
                    |
                    v
              MongoDB Atlas
                    |
                    v
          Data Preprocessing
                    |
                    v
           Feature Engineering
                    |
                    v
             Data Versioning
                  (DVC)
                    |
                    v
          Machine Learning Model
                    |
                    v
          Experiment Tracking
                 (MLflow)
                    |
                    v
          Model Evaluation
                    |
                    v
          Stock Price Prediction
```

Apache Airflow orchestrates the workflow, while Docker provides containerization for the application environment.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Source | IBM API |
| Database | MongoDB Atlas |
| Workflow Orchestration | Apache Airflow |
| Data Versioning | DVC |
| Experiment Tracking | MLflow |
| Containerization | Docker |
| Cloud Platform | AWS |
| Version Control | Git, GitHub |

## Project Workflow

### 1. Data Ingestion
- Connects to the IBM financial market API.
- Retrieves stock market data.
- Automates the data collection workflow.

### 2. Data Storage
- Stores the collected financial data in MongoDB Atlas.
- Organizes data for subsequent preprocessing and analysis.

### 3. Data Preprocessing
- Handles missing and inconsistent values.
- Performs data cleaning and transformation.
- Prepares structured datasets for model development.

### 4. Feature Engineering
- Extracts relevant features from historical market data.
- Transforms raw financial data into model-ready inputs.

### 5. Data Versioning
- Uses DVC to track dataset versions.
- Supports reproducibility and dataset management.

### 6. Model Development and Experiment Tracking
- Develops machine learning models for stock price prediction.
- Uses MLflow to track experiments, parameters and evaluation metrics.

### 7. Workflow Orchestration
- Uses Apache Airflow to organize pipeline tasks.
- Supports automated and scheduled execution of the data processing workflow.

### 8. Containerization and Deployment
- Uses Docker to containerize application components.
- Uses AWS infrastructure as part of the deployment environment.

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Python
- Git
- Docker
- Apache Airflow
- DVC
- Access to MongoDB Atlas
- IBM API credentials
- AWS account (for cloud-related operations)

### 1. Clone the Repository

```bash
git clone https://github.com/amankumarchy5423/Stock-Price-Prediction-using-API-data.git

cd Stock-Price-Prediction-using-API-data
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Configure your API credentials and database connection securely using environment variables.

Example `.env` configuration:

```env
IBM_API_KEY=your_ibm_api_key
MONGODB_URI=your_mongodb_connection_string
```

Do not commit API keys, database credentials or other sensitive information to GitHub.

### 5. Configure the Pipeline

Configure Apache Airflow, its DAGs and the required project dependencies according to the repository structure.

Initialize and configure DVC if required:

```bash
dvc init
```

For an already initialized repository, use the existing DVC configuration rather than initializing it again.

### 6. Run the Application

Start the required services and execute the pipeline using the configured Apache Airflow DAGs and project entry points.

Refer to the repository structure and DAG configuration for the exact execution commands.

## MLOps Implementation

This project incorporates several MLOps practices:

- **Automation:** Apache Airflow manages pipeline execution.
- **Reproducibility:** DVC tracks dataset versions.
- **Experiment Management:** MLflow records model experiments and evaluation metrics.
- **Modularity:** Independent pipeline tasks improve maintainability.
- **Containerization:** Docker provides a consistent application environment.
- **Cloud Integration:** AWS supports the project's cloud infrastructure.

## Future Enhancements

- Implement additional time-series forecasting approaches.
- Introduce model performance monitoring.
- Add automated model retraining.
- Implement CI/CD pipelines for automated testing and deployment.
- Develop an interactive dashboard for stock price visualization.
- Integrate model drift detection and data quality monitoring.

## Author

**Aman Kumar Choudhary**

M.Tech – Artificial Intelligence  
National Institute of Technology Silchar

- GitHub: [@amankumarchy5423](https://github.com/amankumarchy5423)

## License

This project is intended for educational and research purposes.

---

**Disclaimer:** Stock market predictions are inherently uncertain. This project is developed for learning and experimentation and should not be considered financial or investment advice.
