# EquipSense: Audio-Based Predictive Maintenance

Capstone project, MS in Data Science, University of New Haven, 2026. Supervised by Prof. Div Pithadia.

## What it does

EquipSense predicts pump faults from sound. A Random Forest model trained on 74 acoustic features classifies pump recordings as healthy or faulty, reaching 89.5% accuracy on the test data.

On top of the classifier sits a retrieval-based troubleshooting assistant: maintenance documentation is indexed with TF-IDF, and a technician describing a symptom gets an answer drawn from those documents (Gemini for generation, Streamlit for the interface) instead of a bare fault prediction.

## Stack

Python, scikit-learn (Random Forest), TF-IDF retrieval, Gemini API, Streamlit.

## Status

Capstone code is being prepared for upload to this repo.
