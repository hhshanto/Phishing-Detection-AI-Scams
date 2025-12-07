# Generalization and Interpretability of Phishing Detectors Against AI-Generated Scams

## Research Questions

- **RQ1**: How well do phishing detection models trained on human-written emails generalize to AI-generated phishing emails, and vice versa?
- **RQ2**: What linguistic and stylistic features do ML models use to distinguish AI-generated phishing from human-written phishing, and are these features stable across domains?

## Project Structure

- **data/**: Raw and processed datasets
- **code/**: Source code for preprocessing, model training, evaluation, and explainability
- **models/**: Trained model artifacts (SVM, BiLSTM)
- **results/**: Performance metrics, visualizations, and SHAP analysis
- **config/**: Experiment configurations
- **docs/**: Paper drafts and research notes
- **README.md**: Project overview and instructions

## Dataset

**Source**: [Human & LLM-Generated Phishing & Legitimate Emails](https://www.kaggle.com/datasets/francescogreco97/human-llm-generated-phishing-legitimate-emails/data)

The dataset contains 4,000 emails with the following composition:
- Human-written phishing emails
- LLM-generated phishing emails
- Human-written legitimate emails
- LLM-generated legitimate emails

### Download Instructions

1. Install Kaggle CLI:
   ```bash
   pip install kaggle
   ```
2. Download the dataset:
   ```bash
   kaggle datasets download -d francescogreco97/human-llm-generated-phishing-legitimate-emails
   ```
3. Extract and place in `data/raw/`:
   ```bash
   unzip human-llm-generated-phishing-legitimate-emails.zip -d data/raw/
   ```

## Setup Instructions

1. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset (see [Dataset](#dataset) section)
4. Run preprocessing:
   ```bash
   python code/preprocessing/prepare_data.py
   ```

## Workflow

1. **Preprocessing**: `code/preprocessing/prepare_data.py` - Clean and extract features
2. **Model Training**: 
   - `code/models/train_svm.py` - Train SVM classifier
   - `code/models/train_bilstm.py` - Train BiLSTM classifier
3. **Evaluation**: `code/evaluation/evaluate.py` - Test cross-domain generalization
4. **Explainability**: `code/explainability/shap_analysis.py` - Identify key linguistic features

## Evaluation Scenarios

- **Human→AI**: Train on human emails, evaluate on AI-generated
- **AI→Human**: Train on AI emails, evaluate on human-written
- **Mixed (Baseline)**: Train on both sources, evaluate on both

## Models

- **SVM**: Support Vector Machine with RBF kernel
- **BiLSTM**: Bidirectional LSTM with embedding layer

## Results

All results are saved in the `results/` directory:
- `metrics/`: Accuracy, precision, recall, F1, AUC-ROC
- `plots/`: Confusion matrices, ROC curves, cross-domain transfer analysis
- `shap_analysis/`: Feature importance and linguistic pattern analysis

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

