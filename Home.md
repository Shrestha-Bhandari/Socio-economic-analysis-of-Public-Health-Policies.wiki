# Socio-economic Analysis of Public Health Policies

## Overview
- A scalable AI-powered solution for analyzing the socioeconomic impacts of public health policies. This project leverages a fine-tuned LLaMA 3.2B model to help policy analysts quickly derive meaningful insights from complex datasets without getting buried in raw data.

## Key Features

- **Advanced Policy Analysis**: Generate general, comparative, and predictive analysis of public health policies
- **Fine-tuned LLaMA 3.2B**: Specialized model trained on socioeconomic and public health data
- **Interactive Interface**: Streamlit/Gradio dashboard for intuitive policy querying and visualization
- **Comprehensive Data Integration**: Combines structured (Census, World Bank, KFF) and unstructured (policy documents) data

## Data Sources

- US Census socioeconomic indicators
- World Bank data
- KFF health policy data
- Public health policy documents
- Research papers and reports

## Technologies

- **Model**: LLaMA 3.2B with LoRA fine-tuning
- **Pipeline**: Python, HuggingFace Transformers, AWS
- **Search**: FAISS vector database
- **Frontend**: Streamlit

