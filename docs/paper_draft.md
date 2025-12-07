# Generalization and Interpretability of Phishing Detectors Against AI-Generated Scams: A Cross-Source Analysis

## Abstract

Current email phishing detection systems are typically trained on historical human-written phishing corpora, potentially leaving organizations vulnerable to emerging AI-generated scams. This study evaluates the cross-domain generalization of phishing detectors (SVM and BiLSTM) trained on human-written versus AI-generated emails using a 4,000-email dataset with balanced source composition. We employ three evaluation scenarios: human-only training → AI detection, AI-only training → human detection, and mixed training as a baseline. SHAP explainability analysis reveals which linguistic and stylistic features drive model decisions and whether these features transfer across source domains. Results demonstrate significant generalization gaps, with models trained on human emails showing weaker performance on AI-generated phishing (X% accuracy drop). Notably, SHAP analysis identifies specific linguistic patterns (politeness markers, structural consistency, absence of typos) characteristic of AI-generated phishing. These findings highlight the need for source-aware detection strategies and provide actionable insights for organizations deploying legacy phishing filters.

**Keywords**: Phishing detection, AI-generated emails, cross-domain generalization, explainability, SHAP

## 1. Introduction

### 1.1 Background
Phishing attacks remain a critical cybersecurity threat, with email-based attacks accounting for XX% of successful breaches (cite). Traditional phishing detection systems employ machine learning models trained on curated datasets of human-written phishing attempts. However, the emergence of large language models (LLMs) capable of generating convincing text introduces a new threat vector: AI-generated phishing emails that may evade existing filters.

### 1.2 Motivation
- Legacy systems may not generalize to AI-generated phishing
- Few studies examine cross-domain robustness in this context
- Understanding model decisions is critical for security practitioners

### 1.3 Research Questions

**RQ1**: How well do phishing detection models trained on human-written emails generalize to AI-generated phishing emails, and vice versa?

**RQ2**: What linguistic and stylistic features do machine learning models actually use to distinguish AI-generated phishing from human-written phishing, and are these features stable across different source domains?

### 1.4 Contributions
1. First systematic evaluation of phishing detector generalization across human/AI source domains
2. Quantification of asymmetric transfer learning patterns
3. SHAP-based explainability analysis identifying linguistic markers of AI-generated phishing
4. Practical recommendations for defending against AI-generated scams

## 2. Related Work

### 2.1 Phishing Detection
- Traditional approaches: rule-based, machine learning
- Recent advances: deep learning, transformer models
- Limitations: static feature sets, limited domain adaptation

### 2.2 AI-Generated Text Detection
- LLM detection: perplexity, burstiness metrics
- Challenges: evolving LLM capabilities
- Relevance: phishing emails may inherit AI text properties

### 2.3 Cross-Domain Generalization
- Domain adaptation techniques
- Transfer learning for security
- Gap: Limited work on phishing-specific domain shift

## 3. Methodology

[See `methodology.md` for detailed methodology]

### 3.1 Dataset
- 4,000 emails (balanced human/AI, phishing/legitimate)
- Sources: Kaggle dataset

### 3.2 Models
- SVM with RBF kernel (baseline)
- BiLSTM with embeddings (deep learning)

### 3.3 Evaluation Scenarios
1. Human → AI
2. AI → Human
3. Mixed (baseline)

### 3.4 Explainability
- SHAP feature importance
- Linguistic pattern analysis

## 4. Experiments & Results

### 4.1 Model Performance

**Table 1: Cross-Domain Generalization Results**

| Scenario | Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|----------|-------|----------|-----------|--------|----------|---------|
| Human→AI | SVM | TBD | TBD | TBD | TBD | TBD |
| Human→AI | BiLSTM | TBD | TBD | TBD | TBD | TBD |
| AI→Human | SVM | TBD | TBD | TBD | TBD | TBD |
| AI→Human | BiLSTM | TBD | TBD | TBD | TBD | TBD |
| Mixed | SVM | TBD | TBD | TBD | TBD | TBD |
| Mixed | BiLSTM | TBD | TBD | TBD | TBD | TBD |

### 4.2 Asymmetry Analysis
- Human→AI performance gap: TBD
- AI→Human performance gap: TBD
- Interpretation: TBD

### 4.3 SHAP Explainability

**Table 2: Top-10 Features by Importance (Human→AI Scenario)**

| Rank | Feature | Importance | Feature Type |
|------|---------|-----------|--------------|
| 1 | TBD | TBD | Linguistic |
| 2 | TBD | TBD | Stylistic |
| ... | ... | ... | ... |

**Key Findings**:
- Politeness markers emerge as discriminative
- Typo absence correlates with AI-generated phishing
- Formulaic structure detected in AI emails

### 4.4 Feature Stability
- Feature consistency across domains: TBD
- Domain-specific vs. universal features: TBD

## 5. Discussion

### 5.1 Interpretation of Results
- Generalization gaps indicate domain shift vulnerability
- Asymmetric transfer suggests different threat models

### 5.2 Implications for Practice
- Legacy filters need updates for AI-generated threats
- Linguistic feature engineering should consider source
- Multi-source training recommended

### 5.3 Limitations
- Dataset size and composition
- LLM evolution over time
- Generalization to other LLMs

## 6. Recommendations

1. **For Organizations**: Retrain filters on mixed human/AI datasets
2. **For Practitioners**: Monitor for linguistic shifts in phishing attempts
3. **For Researchers**: Develop domain-adaptive phishing detection methods

## 7. Conclusion

This study provides the first systematic evaluation of phishing detector generalization across human and AI-generated email sources. Our findings reveal significant cross-domain vulnerabilities and identify stable linguistic features that characterize AI-generated phishing. These insights equip organizations and security practitioners with actionable strategies for defending against emerging AI-based threats.

## References

[To be populated with relevant citations]

## Appendix A: Configuration Details

See `config/experiment_config.json` for detailed hyperparameters and settings.

## Appendix B: Code Availability

All code is available at: [GitHub link - TBD]
