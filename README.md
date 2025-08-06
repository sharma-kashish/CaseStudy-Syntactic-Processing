#  Identifying Key Entities in Recipe Data Using CRF

##  Project Overview

This project focuses on building a Named Entity Recognition (NER) system that automatically extracts **ingredients**, **quantities**, and **units** from free-form recipe data. Using a **Conditional Random Fields (CRF)** model, we transform unstructured culinary text into structured data, enabling advanced features like recipe search, meal planning, and dietary recommendations.

---

##  Business Objective

The goal is to enhance online cooking platforms and meal-planning apps by:

- Reducing manual tagging of recipe components  
- Enabling smart search/filtering by ingredients or portion sizes  
- Supporting dietary tracking and grocery planning  
- Powering intelligent recommendation engines  

---

##  Dataset

- **Format**: JSON  
- **Fields**:
  - `input`: Raw ingredient list  
  - `pos`: Corresponding entity labels (`ingredient`, `unit`, `quantity`)  
- **Samples**: 285 recipes (after cleaning: 280)

---

##  Approach & Features

- **Model**: `sklearn-crfsuite` CRF  
- **Features**:
  - Token-level: lemma, POS, shape, digit/punctuation checks  
  - Regex patterns for fractions, decimals, and numbers  
  - Boolean flags: `is_unit`, `is_quantity`, `is_fraction`, etc.  
  - Contextual window: ±2 tokens with BOS/EOS indicators  

- **Class imbalance handling**:
  - Inverse frequency weighting  
  - Penalty factor applied to dominant `ingredient` class

---



##  Key Insights

- Ingredient extraction is near-perfect across all samples  
- Most misclassifications involve ambiguous measurement terms like `"pinch"`, `"tsp"`, `"a"`, or connectors like `"to"`  
- Feature weighting and bias adjustment significantly improved unit and quantity detection  

---
## Author

Created by [@sharma-kashish] - feel free to contact!

---
```bash
pip install sklearn-crfsuite spacy
python -m spacy download en_core_web_sm

---

