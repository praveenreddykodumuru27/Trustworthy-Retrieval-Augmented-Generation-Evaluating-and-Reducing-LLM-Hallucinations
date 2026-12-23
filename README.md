# Trustworthy Retrieval-Augmented Generation: Evaluating and Reducing LLM Hallucinations

## Project Overview

This project investigates the reliability of Large Language Models (LLMs) by evaluating and reducing hallucinations in Retrieval-Augmented Generation (RAG) systems. It was developed as part of an MSc dissertation at Northumbria University under the LD7236 Professional Practice in Computing and Digital Technologies Project module.

The research focuses on improving evidence consistency through evidence-constrained prompting, automated claim verification, source attribution, and controlled answer revision or abstention. The project also examines the trade-offs between response reliability, answer coverage, and computational efficiency.

## Research Objectives

- Establish a reproducible hallucination detection benchmark using the RAGTruth dataset.
- Implement baseline and enhanced RAG configurations.
- Identify unsupported claims using Natural Language Inference (NLI).
- Evaluate evidence consistency, precision, recall, F1-score, latency, and token consumption.
- Investigate system robustness under perturbed source evidence.
- Develop an interactive dashboard for visualising experimental findings.

## Methodology

The research follows a quantitative experimental approach using 300 cases sampled from the publicly available RAGTruth dataset. The dataset is divided into 119 development cases and 181 test cases using source-based partitioning to minimise data leakage.

Two configurations are evaluated:

- **Baseline:** Response generation using the original task prompt and provided source evidence without additional verification safeguards.
- **Enhanced:** Evidence-constrained prompting, source attribution, automated claim verification, and controlled revision or abstention.

Qwen2.5-1.5B-Instruct is used for response generation, while DeBERTaV3 provides NLI-based claim verification. Experiments are implemented in Python using Google Colab.

## Technologies Used

- Python
- Google Colab and Jupyter Notebook
- Hugging Face Transformers
- PyTorch
- Qwen2.5-1.5B-Instruct
- DeBERTaV3
- Pandas and NumPy
- Scikit-learn
- Streamlit and Plotly
- RAGTruth Dataset

## Experimental Results

| Evaluation Metric | Baseline | Enhanced |
|---|---:|---:|
| Evidence Support Ratio | 0.418 | 0.514 |
| Mean Entailment | 0.369 | 0.459 |
| Answer Coverage | 100% | 90.06% |
| Average Latency | 5.21s | 11.31s |
| Average Token Consumption | 759 | 2,314 |

The hallucination detection model achieved a precision of approximately 49%, recall of 99%, and F1-score of 66%.

The findings demonstrate that layered verification safeguards improve automated evidence-consistency scores. However, these improvements introduce additional computational costs and reduced answer coverage.

## Interactive Streamlit Dashboard

The Trustworthy RAG Explorer provides an interactive interface for exploring research data and experimental outcomes.

Key features include:

- Dataset overview and descriptive statistics.
- Exploratory data analysis.
- Hallucination annotation inspection.
- Baseline and enhanced performance comparison.
- Robustness analysis.
- Interactive charts and experimental result visualisations.

## Installation and Execution

Clone the repository:

`git clone https://github.com/YOUR_USERNAME/trustworthy-rag-hallucination-mitigation.git`

Navigate to the Streamlit application directory and install the required dependencies:

`pip install -r requirements.txt`

Launch the dashboard:

`streamlit run app.py`

The application can be accessed locally at http://localhost:8501.

The experimental notebook can be opened using Google Colab or Jupyter Notebook.

## Dataset

The research uses the publicly available RAGTruth hallucination corpus:

https://github.com/ParticleMedia/RAGTruth

## Limitations and Future Work

The system evaluates consistency against provided source evidence rather than independently establishing real-world factual accuracy. Future improvements include independent factual verification, stronger claim verification models, optimised computational efficiency, larger experimental datasets, and integration with live document retrieval pipelines.

## Conclusion

This project demonstrates the potential of combining evidence-constrained generation and automated claim verification to improve RAG reliability. Although hallucinations cannot be completely eliminated, the findings provide practical insights into developing more trustworthy, transparent, and evidence-grounded AI systems.

## Acknowledgements

Northumbria University, the dissertation supervisor, RAGTruth researchers, and the open-source AI community are acknowledged for their contributions and resources.

**Developed as an MSc Dissertation Research Project — Northumbria University, 2027.**
