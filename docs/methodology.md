# Methodology

## Research Design

This study evaluates cross-domain generalization of phishing detection models using a controlled experimental design with three evaluation scenarios.

## Dataset

**Source**: [Human & LLM-Generated Phishing & Legitimate Emails](https://www.kaggle.com/datasets/francescogreco97/human-llm-generated-phishing-legitimate-emails/data)

- **Size**: 4,000 emails
- **Composition**: 
  - Human-written phishing
  - LLM-generated phishing
  - Human-written legitimate
  - LLM-generated legitimate
- **Split**: 70% training, 30% testing

## Data Preprocessing

1. **Text Cleaning**
   - Remove special characters and HTML tags
   - Convert to lowercase
   - Remove extra whitespace

2. **Feature Extraction**
   - **Linguistic Features**:
     - Polarity (sentiment)
     - Subjectivity
     - Readability scores (Flesch-Kincaid)
     - Average word/sentence length
     - Presence of urgency keywords
   
   - **Stylistic Features**:
     - Character n-grams
     - Word n-grams
     - Presence of typos and misspellings
     - URL count and patterns
     - Capitalization ratio
   
   - **Semantic Features**:
     - TF-IDF vectors
     - Word embeddings (Word2Vec/GloVe)

## Models

### SVM (Support Vector Machine)
- **Kernel**: RBF (Radial Basis Function)
- **Hyperparameters**:
  - C: 1.0
  - Gamma: scale
- **Input**: TF-IDF vectors + linguistic features
- **Baseline model for comparison**

### BiLSTM (Bidirectional LSTM)
- **Architecture**:
  - Embedding layer (128 dimensions)
  - Bidirectional LSTM (64 units)
  - Dropout (0.5)
  - Dense output layer with sigmoid activation
- **Hyperparameters**:
  - Epochs: 20
  - Batch size: 32
  - Optimizer: Adam
  - Loss: Binary crossentropy

## Evaluation Scenarios

### Scenario 1: Human → AI
- **Training**: Human-written emails only
- **Testing**: AI-generated emails only
- **Purpose**: Evaluate vulnerability of legacy filters to AI-generated phishing

### Scenario 2: AI → Human
- **Training**: AI-generated emails only
- **Testing**: Human-written emails only
- **Purpose**: Assess asymmetry in transfer learning

### Scenario 3: Mixed (Baseline)
- **Training**: Both human and AI emails
- **Testing**: Both human and AI emails
- **Purpose**: Establish upper bound performance with mixed training

## Evaluation Metrics

For each scenario, we calculate:
- **Accuracy**: Overall correctness
- **Precision**: True positives / (True positives + False positives)
- **Recall**: True positives / (True positives + False negatives)
- **F1-Score**: Harmonic mean of precision and recall
- **AUC-ROC**: Area under the Receiver Operating Characteristic curve

## Explainability Analysis

### SHAP (SHapley Additive exPlanations)
1. **Feature Importance Ranking**
   - Identify top-10 features driving model decisions
   - Compare across scenarios

2. **Feature Stability**
   - Assess consistency of important features across domains
   - Identify domain-specific vs. universal features

3. **Linguistic Pattern Analysis**
   - Map SHAP-identified features to known LLM linguistic properties
   - Analyze politeness markers, formulaic structures, typo absence

## Statistical Analysis

- **Cross-validation**: 5-fold stratified cross-validation
- **Confidence Intervals**: 95% CI for all metrics
- **Statistical Tests**: McNemar's test for model comparison

## Implementation Tools

- **Data Processing**: Pandas, NumPy
- **Feature Extraction**: NLTK, TextBlob, scikit-learn
- **Model Training**: scikit-learn (SVM), TensorFlow (BiLSTM)
- **Explainability**: SHAP
- **Visualization**: Matplotlib, Seaborn
- **Evaluation**: scikit-learn metrics

## Expected Outcomes

1. Quantified cross-domain generalization gaps
2. Identification of asymmetric transfer patterns
3. Explainable linguistic features for phishing detection
4. Recommendations for domain-adaptive detection strategies
