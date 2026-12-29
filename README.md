<div align="center">

# 🚗 Vehicle MLOps Platform

### From raw data to a deployed machine-learning application — automated, reproducible, and cloud-powered.

<p>
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/MLOps-End--to--End-7B61FF?style=for-the-badge">
  <img src="https://img.shields.io/badge/Cloud-AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">
  <img src="https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
  <img src="https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
</p>

**A production-oriented machine-learning pipeline that brings together data engineering, model development, cloud storage, containerization, and continuous deployment.**

</div>

---

## ✨ Project Overview

Vehicle MLOps Platform is an end-to-end machine-learning project designed to demonstrate how an ML solution can move beyond experimentation and become a deployable application.

The project follows a modular pipeline architecture: data is ingested from **MongoDB Atlas**, validated and transformed, used to train a model, and then evaluated before the approved model is pushed to **Amazon S3**.

A prediction application exposes the trained model, while a **Docker + GitHub Actions + self-hosted EC2 runner** workflow automates the build and deployment process.

The goal is to make the complete ML lifecycle **modular, reproducible, maintainable, and deployable**.

## 🧭 End-to-End Workflow

```text
                  ┌──────────────────────┐
                  │   Source Dataset     │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │    MongoDB Atlas     │
                  │   Data Repository    │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │    Data Ingestion    │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │    Data Validation   │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │  Data Transformation │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │     Model Trainer    │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │   Model Evaluation   │
                  └──────────┬───────────┘
                             │
                    Performance accepted?
                       ┌────┴────┐
                       │         │
                      Yes        No
                       │         └──► Retain existing model
                       ▼
                  ┌──────────────────────┐
                  │     Model Pusher     │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │    Amazon S3 Model   │
                  │       Registry       │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │  Prediction Pipeline │
                  │    Web Application   │
                  └──────────────────────┘

       CI/CD: GitHub Actions → Self-hosted EC2 Runner
                         → Docker → Amazon ECR → EC2
```

## 🧰 Technology Stack

| Area | Tools / Services | Purpose |
|---|---|---|
| Language | Python 3.10 | Core development and ML pipeline |
| Project Structure | `setup.py`, `pyproject.toml` | Local package installation and imports |
| Environment | Conda, pip | Environment management and dependencies |
| Data Storage | MongoDB Atlas | Cloud-hosted source dataset |
| Data Analysis | Jupyter Notebook, Pandas | EDA and feature engineering |
| Data Pipeline | Custom Python Components | Ingestion, validation, transformation and training |
| Logging & Debugging | Python Logging, Custom Exceptions | Traceability and error handling |
| Model Persistence | Amazon S3 | Store and retrieve trained models |
| Cloud Infrastructure | AWS IAM, S3, ECR, EC2 | Cloud storage, access management and deployment |
| Containerization | Docker | Package application and dependencies |
| CI/CD | GitHub Actions, Self-hosted Runner | Automated build and deployment |
| Web Application | Python, HTML, CSS | Prediction interface |

## 🚀 Key Features

### 🏗️ Modular ML Pipeline
- Separate components for Data Ingestion, Data Validation, Data Transformation, Model Training, Model Evaluation and Model Pushing.
- Configuration and artifact entities maintain structured component inputs and outputs.
- A centralized training pipeline coordinates the complete workflow.

### 🗄️ MongoDB-Based Data Ingestion
- Dataset stored in MongoDB Atlas.
- Python connects to the database, retrieves records in document/key-value format, and converts them into a Pandas DataFrame.
- Database connection details are supplied through environment variables.

### 🔍 Data Validation & Transformation
- Dataset schema maintained in a dedicated YAML configuration.
- Validation utilities check incoming data against the expected schema.
- Dedicated transformation component prepares data for model training.

### 🧠 Model Training & Evaluation
- Model training is isolated from the rest of the pipeline.
- Model evaluation checks the newly trained model against a configured acceptance threshold.
- The model-pusher component publishes the accepted model to cloud storage.

### ☁️ AWS Model Storage
- Amazon S3 is used to store and retrieve model artifacts.
- AWS connection and S3 estimator utilities separate cloud operations from ML logic.
- A centralized location is maintained for model artifacts.

### 🌐 Prediction Application
- Separate prediction pipeline loads the model and generates predictions.
- Application includes static assets and HTML templates for its web interface.
- A `/training` route can be used to trigger model training.

### 🔁 Automated CI/CD
- GitHub Actions workflow configured in `.github/workflows/aws.yaml`.
- A self-hosted runner on an Ubuntu EC2 instance executes the deployment workflow.
- Docker packages the application into a container image.
- Amazon ECR stores the image, which is then used for deployment on EC2.

## 🧩 Pipeline Components

| Component | Responsibility |
|---|---|
| **Data Ingestion** | Connects to MongoDB Atlas, fetches source records and creates the ingestion dataset/artifact. |
| **Data Validation** | Validates the incoming dataset using the project's schema configuration. |
| **Data Transformation** | Applies preprocessing and feature transformations. |
| **Model Trainer** | Trains the machine-learning model and produces a trained-model artifact. |
| **Model Evaluation** | Evaluates the newly trained model and determines whether it meets the configured acceptance threshold. |
| **Model Pusher** | Pushes an accepted model to the configured Amazon S3 location. |
| **Prediction Pipeline** | Loads the available model and produces predictions for application inputs. |

## 📁 Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── aws.yaml                 # CI/CD workflow
├── notebook/
│   ├── mongoDB_demo.ipynb           # MongoDB connection demo
│   └── EDA_and_Feature_Engineering.ipynb
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_validation.py
│   │   ├── data_transformation.py
│   │   ├── model_trainer.py
│   │   ├── model_evaluation.py
│   │   └── model_pusher.py
│   ├── configuration/
│   │   ├── mongo_db_connections.py
│   │   └── aws_connection.py
│   ├── constants/
│   │   └── __init__.py
│   ├── data_access/
│   │   └── proj1_data.py
│   ├── entity/
│   │   ├── config_entity.py
│   │   ├── artifact_entity.py
│   │   ├── estimator.py
│   │   └── s3_estimator.py
│   ├── pipeline/
│   │   ├── training_pipeline.py
│   │   └── prediction_pipeline.py
│   ├── aws_storage/
│   ├── utils/
│   │   └── main_utils.py
│   ├── exception/
│   └── logger/
├── static/                          # Front-end static assets
├── templates/                       # HTML templates
├── config/
│   └── schema.yaml                  # Dataset schema
├── artifact/                        # Generated pipeline artifacts
├── app.py                           # Web application entry point
├── demo.py                          # Pipeline execution
├── template.py                      # Project scaffold generator
├── setup.py
├── pyproject.toml
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### 2. Create and Activate Environment

```bash
conda create -n vehicle python=3.10 -y
conda activate vehicle
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Install the project as a local package:

```bash
pip install -e .
```

Verify the environment:

```bash
pip list
```

### 4. Configure Environment Variables

Create the required environment variables before running the pipeline.

| Variable | Purpose |
|---|---|
| `MONGODB_URL` | MongoDB Atlas connection string |
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key |
| `AWS_DEFAULT_REGION` | AWS region |

**PowerShell:**

```powershell
$env:MONGODB_URL="your-mongodb-connection-string"
$env:AWS_ACCESS_KEY_ID="your-access-key"
$env:AWS_SECRET_ACCESS_KEY="your-secret-key"
$env:AWS_DEFAULT_REGION="us-east-1"
```

**Bash:**

```bash
export MONGODB_URL="your-mongodb-connection-string"
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-east-1"
```

Replace the example values with your own credentials.

**Important:** Never commit credentials, access keys, passwords or `.env` files containing secrets to GitHub.

### 5. Run the Training Pipeline

```bash
python demo.py
```

### 6. Launch the Web Application

```bash
python app.py
```

Open the local address printed by the application in your browser.

## ☁️ Cloud & Deployment Architecture

The deployment workflow connects the source repository to AWS infrastructure.

1. **GitHub Actions** detects a qualifying repository push and starts the workflow.
2. A **self-hosted GitHub Actions runner** on an Ubuntu EC2 instance executes the workflow.
3. **Docker** builds the application image.
4. **Amazon ECR** stores the built container image.
5. The EC2 deployment environment retrieves and runs the image.
6. The application serves prediction requests through its configured web port.

Separately, the ML pipeline uses **Amazon S3** to store and retrieve model artifacts. This separates model artifact storage from the container image registry.

### AWS Services Used

| AWS Service | Role |
|---|---|
| IAM | Controls access for the application and deployment workflow |
| S3 | Stores model artifacts |
| ECR | Hosts Docker images |
| EC2 | Runs the self-hosted runner and deployed application |

### Project Cloud Configuration

```text
AWS Region:          us-east-1
S3 Bucket:           my-model-mlopsproj
S3 Model Prefix:     model-registry
ECR Repository:      vehicleproj
EC2 Instance Name:   vehicledata-machine
```

## 🔐 Security Considerations

- Use least-privilege IAM policies instead of broad administrator permissions for routine operations.
- Prefer EC2 IAM roles or short-lived credentials over long-lived access keys wherever possible.
- Restrict MongoDB Atlas network access to trusted IP addresses.
- Keep S3 buckets private and grant access through IAM policies.
- Store GitHub deployment credentials in GitHub Actions Secrets.
- Restrict EC2 security-group inbound rules to required ports and trusted source IP ranges.
- Rotate credentials if they are accidentally exposed.

## 🧪 Experiments & Notebooks

The `notebook/` directory contains the exploratory work used during development.

- **mongoDB_demo.ipynb:** Demonstrates connecting to MongoDB Atlas and uploading/retrieving the dataset.
- **EDA and Feature Engineering Notebook:** Supports dataset exploration and preprocessing decisions.

These notebooks complement the modular production pipeline.

## 🛠️ Configuration & Customization

Before running the project in a new environment, review:

- `requirements.txt` for Python dependencies.
- `setup.py` and `pyproject.toml` for local package configuration.
- `config/schema.yaml` for the expected dataset schema.
- `src/constants/__init__.py` for shared constants and cloud configuration.
- Environment variables for MongoDB and AWS connectivity.
- GitHub Actions workflow for the correct ECR repository, region, runner and deployment commands.

The model evaluation threshold is configured through:

```python
MODEL_EVALUATION_CHANGED_THRESHOLD_SCORE = 0.02
```

Confirm how this threshold is applied in the evaluation component before changing it.

## 🗺️ Execution at a Glance

| Stage | Main Action | Output |
|---|---|---|
| 1 | Store source data in MongoDB Atlas | Cloud-hosted dataset |
| 2 | Run Data Ingestion | Ingested data artifact |
| 3 | Validate the dataset | Validation result |
| 4 | Transform the data | Transformed features |
| 5 | Train the model | Trained model artifact |
| 6 | Evaluate model performance | Evaluation result |
| 7 | Push accepted model | Model artifact in S3 |
| 8 | Build and publish container | Docker image in ECR |
| 9 | Deploy application | Running prediction web app on EC2 |

## 📌 What This Project Demonstrates

This project brings together several practical engineering concepts central to deploying machine-learning systems:

- Designing a modular, component-based ML pipeline.
- Separating configuration, artifacts, data access and business logic.
- Connecting a Python application to a cloud-hosted NoSQL database.
- Validating and transforming data before model training.
- Evaluating models before promoting them to shared storage.
- Managing model artifacts independently from application containers.
- Containerizing an ML application with Docker.
- Automating build and deployment workflows with GitHub Actions.
- Using AWS infrastructure to host and serve an ML application.
- Handling logs, exceptions and environment-based configuration.

---

<div align="center">

### ⭐ If you find this project interesting, consider giving the repository a star!

**Built to demonstrate the journey from ML experimentation to cloud deployment.**

</div>