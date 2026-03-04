# Deep Learning with Artificial Neural Networks (ANN)

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A comprehensive collection of Deep Learning projects using Artificial Neural Networks (ANN) in PyTorch, demonstrating both **regression** and **classification** tasks with outstanding performance metrics.

## 📋 Table of Contents
- [Overview](#overview)
- [Projects](#projects)
- [Key Achievements](#key-achievements)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Technologies](#technologies)
- [Author](#author)

## 🎯 Overview

This repository showcases my expertise in building **Artificial Neural Networks** using PyTorch for solving real-world machine learning problems. The projects demonstrate proficiency in:

- **Neural Network Architecture Design**
- **Data Preprocessing & Feature Engineering**
- **Model Training & Optimization**
- **Performance Evaluation**
- **Both Regression and Classification Tasks**

## 🚀 Projects

### 1. Power Plant Energy Output Prediction (Regression)

**Objective:** Predict hourly electrical energy output of a Combined Cycle Power Plant based on environmental conditions.

**Dataset:** 9,568 samples with 4 environmental features (Temperature, Vacuum, Pressure, Humidity)

**Model Architecture:**
```
Input (4 features) → Hidden Layer 1 (6 neurons) → Hidden Layer 2 (6 neurons) → Output (1 neuron)
```

**Results:**
- ✅ **MSE Loss:** 19.61
- ✅ **RMSE:** 4.43 MW
- ✅ **R² Score:** 0.93
- ✅ **Training Epochs:** 100
- ✅ **Parameters:** ~80

**Key Features:**
- StandardScaler normalization for feature scaling
- Adam optimizer with MSE loss
- Validation monitoring with model checkpointing
- Loss convergence from 206k → 19.61

📁 [View Project Details →](./powerplant-regression/)

---

### 2. Date Fruit Classification (Multi-Class Classification)

**Objective:** Classify 7 varieties of date fruits based on morphological and color features.

**Dataset:** 898 samples with 34 features across 7 date fruit varieties:
- BERHI
- DEGLET
- DOKOL
- IRAQI
- ROTANA
- SAFAVI
- SOGAY

**Model Architecture:**
```
Input (34 features) → Hidden Layer 1 (64 neurons) → Hidden Layer 2 (64 neurons) → Output (7 classes)
```

**Results:**
- ✅ **Test Accuracy:** 99.30%
- ✅ **Correct Predictions:** 713/718
- ✅ **Training Epochs:** 100
- ✅ **Parameters:** ~4,700
- ✅ **Loss Function:** Cross-Entropy

**Key Features:**
- Label encoding for multi-class classification
- StandardScaler normalization
- CrossEntropyLoss with softmax activation
- PCA visualization for dimensionality reduction

📁 [View Project Details →](./date-fruit-classification/)

---

## 🏆 Key Achievements

| Project | Task | Metric | Score | Dataset Size |
|---------|------|--------|-------|--------------|
| **Power Plant** | Regression | MSE | 19.61 | 9,568 samples |
| **Power Plant** | Regression | R² Score | 0.93 | 9,568 samples |
| **Date Fruit** | Classification | Accuracy | **99.30%** | 898 samples |
| **Date Fruit** | Classification | Precision | ~99%+ | 898 samples |

### Performance Highlights:
- 🎯 **99.30% classification accuracy** on date fruit dataset
- 📉 **MSE of 19.61** on energy prediction (RMSE: 4.43 MW)
- 🔄 Successfully handled both **regression** and **classification** tasks
- ⚡ Efficient training with **100 epochs** for both projects
- 📊 Demonstrated **R² score of 0.93** indicating excellent model fit

## 💻 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/Kareena-Shaik03/ann-deep-learning-projects.git
cd ann-deep-learning-projects
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

## 📁 Project Structure

```
ann-deep-learning-projects/
│
├── README.md                          # This file
├── requirements.txt                   # Project dependencies
├── LICENSE                           # MIT License
│
├── powerplant-regression/            # Project 1: Energy Prediction
│   ├── README.md                     # Detailed project documentation
│   ├── data/
│   │   └── powerplant_data.csv      # Dataset
│   ├── models/
│   │   └── best_model.pt            # Saved model
│   ├── notebooks/
│   │   └── power_plant_ann.ipynb    # Training notebook
│   ├── src/
│   │   ├── model.py                 # ANN architecture
│   │   ├── train.py                 # Training script
│   │   └── evaluate.py              # Evaluation script
│   └── results/
│       └── training_loss.png        # Loss visualization
│
├── date-fruit-classification/        # Project 2: Fruit Classification
│   ├── README.md                     # Detailed project documentation
│   ├── data/
│   │   └── DateFruit_Dataset.csv    # Dataset
│   ├── models/
│   │   └── best_model.pt            # Saved model
│   ├── notebooks/
│   │   └── date_fruit_ann.ipynb     # Training notebook
│   ├── src/
│   │   ├── model.py                 # ANN architecture
│   │   ├── train.py                 # Training script
│   │   └── evaluate.py              # Evaluation script
│   └── results/
│       ├── training_loss.png        # Loss visualization
│       └── pca_visualization.png    # PCA plot
│
└── notebooks/
    └── Neuron___ANN.ipynb            # Combined notebook (all projects)
```

## 🚀 Quick Start

### Power Plant Energy Prediction

```bash
cd powerplant-regression

# Train the model
python src/train.py

# Make predictions
python src/evaluate.py
```

### Date Fruit Classification

```bash
cd date-fruit-classification

# Train the model
python src/train.py

# Evaluate on test set
python src/evaluate.py
```

### Using Jupyter Notebooks

```bash
# Open the combined notebook
jupyter notebook notebooks/Neuron___ANN.ipynb

# Or individual project notebooks
jupyter notebook powerplant-regression/notebooks/power_plant_ann.ipynb
jupyter notebook date-fruit-classification/notebooks/date_fruit_ann.ipynb
```

## 🛠️ Technologies

### Deep Learning Framework
- **PyTorch 2.0+** - Neural network implementation
- **torch.nn** - Building ANN architectures
- **torch.optim** - Adam optimizer

### Data Processing
- **Pandas** - Data manipulation
- **NumPy** - Numerical operations
- **Scikit-learn** - Preprocessing, train-test split, metrics

### Visualization
- **Matplotlib** - Loss curves and visualizations
- **Seaborn** - Statistical plots

### Model Evaluation
- **MSE, RMSE, R²** - Regression metrics
- **Accuracy, Precision** - Classification metrics
- **PCA** - Dimensionality reduction

## 📊 Detailed Results

### Project 1: Power Plant (Regression)

**Training Progress:**
| Epoch | Training Loss | Validation Loss |
|-------|---------------|-----------------|
| 1 | 206,003 | 203,109 |
| 10 | 5,411 | 4,555 |
| 50 | 21.80 | 20.26 |
| 100 | 21.40 | 20.11 |

**Final Metrics:**
- Train MSE: 21.16
- Test MSE: **19.61**
- Test RMSE: **4.43**
- R² Score: **0.93**

### Project 2: Date Fruit (Classification)

**Training Progress:**
| Epoch | Training Loss |
|-------|---------------|
| 1 | 1.627 |
| 10 | 0.263 |
| 50 | 0.077 |
| 100 | **0.024** |

**Final Metrics:**
- Total Test Samples: 718
- Correct Predictions: 713
- Test Accuracy: **99.30%**
- Loss: 0.024

## 🎓 Learning Outcomes

Through these projects, I demonstrated:

1. ✅ **Neural Network Design** - Architecting ANNs for different tasks
2. ✅ **Data Preprocessing** - Feature scaling, encoding, normalization
3. ✅ **Training Optimization** - Loss minimization, convergence analysis
4. ✅ **Model Evaluation** - Multiple metrics, validation strategies
5. ✅ **PyTorch Proficiency** - End-to-end implementation
6. ✅ **Problem Solving** - Adapting ANNs to regression and classification

## 🔮 Future Enhancements

### Model Improvements
- [ ] Add dropout layers for regularization
- [ ] Implement batch normalization
- [ ] Experiment with different architectures (3-4 layers)
- [ ] Try different activation functions (LeakyReLU, ELU)
- [ ] Implement learning rate scheduling
- [ ] Add early stopping mechanism

### Feature Engineering
- [ ] Feature importance analysis
- [ ] Polynomial features
- [ ] Feature interaction terms
- [ ] Domain-specific features

### Deployment
- [ ] Create REST API with FastAPI
- [ ] Build web interface for predictions
- [ ] Docker containerization
- [ ] Model versioning with MLflow

## 📈 Model Comparison

| Aspect | Power Plant (Regression) | Date Fruit (Classification) |
|--------|--------------------------|----------------------------|
| **Task** | Regression | Multi-class Classification |
| **Features** | 4 | 34 |
| **Hidden Layers** | 2 (6, 6) | 2 (64, 64) |
| **Output** | 1 (continuous) | 7 (classes) |
| **Loss Function** | MSE | CrossEntropy |
| **Activation** | ReLU | ReLU + Softmax |
| **Performance** | MSE: 19.61 | Accuracy: 99.30% |
| **Parameters** | ~80 | ~4,700 |

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest enhancements
- Submit pull requests

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Kareena Shaik**

- 💼 LinkedIn: [linkedin.com/in/kareena-shaik](https://linkedin.com/in/kareena-shaik)
- 🐙 GitHub: [@Kareena-Shaik03](https://github.com/Kareena-Shaik03)
- 📧 Email: shaik.kareena03@gmail.com

## 🙏 Acknowledgments

- UCI Machine Learning Repository for the datasets
- PyTorch community and documentation
- Research papers on neural network architectures

## 📚 References

- [Power Plant Dataset - UCI](https://archive.ics.uci.edu/ml/datasets/Combined+Cycle+Power+Plant)
- [Date Fruit Dataset - UCI](https://archive.ics.uci.edu/ml/datasets/Date+Fruit+Datasets)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Deep Learning Book by Ian Goodfellow](https://www.deeplearningbook.org/)

---

⭐ If you found this project helpful, please consider giving it a star!

**Last Updated:** January 2025

---

## 📊 Quick Stats

```
📁 Projects: 2
🎯 Tasks: Regression + Classification
📊 Total Samples: 10,466
🏆 Best Accuracy: 99.30%
📉 Best MSE: 19.61
⚡ Framework: PyTorch
```
