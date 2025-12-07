# Research Notes

## Project Overview
Investigating generalization and interpretability of phishing detectors against AI-generated scams using cross-source analysis.

## Key Observations

### Dataset Characteristics
- Total emails: 4,000
- Balanced composition: Human-written and LLM-generated
- Classes: Phishing vs. Legitimate
- Sources: Human-authored and AI-generated

### Initial Findings
- [ ] Distribution of emails across categories
- [ ] Linguistic patterns in human vs. AI-generated emails
- [ ] Common phishing indicators

### Model Performance Notes
- SVM baseline accuracy: TBD
- BiLSTM baseline accuracy: TBD
- Cross-domain transfer performance: TBD

### Challenges & Considerations
1. **Domain Shift**: Models trained on human emails may struggle with AI-generated ones
2. **Feature Stability**: Need to identify which features are stable across domains
3. **Interpretability**: SHAP analysis critical for understanding model decisions
4. **Class Imbalance**: Monitor for potential biases in training

### Literature Review
- Current phishing detection systems rely on historical human-written emails
- LLM-generated text exhibits different linguistic patterns (politeness, consistency)
- Few studies focus on cross-domain generalization in phishing detection

## Hypotheses
- H1: Models trained on human emails will perform worse on AI-generated emails (asymmetric transfer)
- H2: BiLSTM will be more robust to domain shift than SVM
- H3: SHAP features will reveal politeness markers and structural consistency in AI-generated phishing

## Next Steps
- [ ] Complete data exploration and visualization
- [ ] Extract linguistic features (TF-IDF, embeddings)
- [ ] Implement SVM baseline
- [ ] Implement BiLSTM model
- [ ] Run cross-domain evaluation
- [ ] Perform SHAP analysis
- [ ] Write paper draft
