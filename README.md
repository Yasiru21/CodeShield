# 🔒 ML-Based Secure Code Review Platform for JavaScript/Node.js

A machine learning-powered secure code review platform that detects common security vulnerabilities in JavaScript/Node.js web application source code. The platform combines machine learning-based vulnerability detection with AI-generated explanations and remediation recommendations to help developers identify and fix security weaknesses early in the development lifecycle.

---

## 📖 Overview

Static Application Security Testing (SAST) tools traditionally rely on predefined rules and pattern matching to detect vulnerabilities. While effective for known patterns, these tools often struggle with vulnerability variants and can produce high false-positive rates.

This project explores a machine learning-based approach that learns security patterns directly from labeled vulnerable and secure JavaScript/Node.js code samples. The platform evaluates the effectiveness of ML-based vulnerability detection against:

- Rule-based vulnerability scanning
- LLM-prompted vulnerability detection

In addition, the platform provides AI-generated, beginner-friendly explanations and remediation guidance for detected vulnerabilities.

---

## 🎯 Project Objectives

- Detect common security vulnerabilities in JavaScript/Node.js source code using machine learning.
- Build a curated dataset of vulnerable and secure JavaScript/Node.js code samples.
- Compare ML-based vulnerability detection against rule-based and LLM-based approaches.
- Generate beginner-friendly vulnerability explanations and remediation recommendations.
- Provide a web-based platform for secure code review and learning secure coding practices.

---

## 🚀 Features

### Security Analysis

- Machine Learning-Based Vulnerability Detection
- Rule-Based Vulnerability Scanner
- Risk Scoring System
- Vulnerability Classification
- Security Report Generation
- Scan History Tracking

### AI-Powered Assistance

- AI-Generated Vulnerability Explanations
- Context-Aware Remediation Suggestions
- Beginner-Friendly Security Guidance
- Finding-Specific Recommendations

### Platform Features

- User Authentication and Management
- Source Code Upload
- Copy-Paste Code Analysis
- Interactive Dashboard
- PDF Report Export

---

## 🔍 Supported Vulnerabilities

The platform focuses on detecting the following vulnerability categories:

- Hardcoded Credentials
- Unsafe `eval()` Usage
- SQL Injection Patterns
- NoSQL Injection Patterns
- Insecure CORS Configuration
- Weak or Hardcoded JWT Secrets
- Plain-Text Password Handling
- Insecure File Upload Validation

---

## 🏗️ System Architecture

```text
User
  │
  ▼
React Frontend
  │
  ▼
Node.js / Express Backend
  │
  ├── ML-Based Detection Engine
  ├── Rule-Based Scanner
  ├── Risk Scoring Module
  ├── AI Explanation Module
  └── Report Generator
  │
  ▼
Database (MongoDB / MySQL)
```

---

## 🧠 Machine Learning Pipeline

### Dataset Collection

The dataset is constructed using:

- Public vulnerability datasets
- GitHub vulnerability-fixing commits
- CVE-linked repositories
- Manually validated code samples

### Data Processing

- Source code tokenization
- Code normalization
- Abstract Syntax Tree (AST) feature extraction
- Code embedding generation

### Models

The project evaluates multiple approaches including:

#### Traditional Machine Learning

- Random Forest
- Support Vector Machine (SVM)

#### Transformer-Based Models

- CodeBERT
- GraphCodeBERT (Optional)

---

## 📊 Evaluation Metrics

The following metrics are used to evaluate model performance:

### Detection Metrics

- Precision
- Recall
- F1-Score
- Accuracy
- False Positive Rate (FPR)
- False Negative Rate (FNR)

### Comparative Evaluation

Comparison between:

1. ML-Based Detection
2. Rule-Based Detection
3. LLM-Prompted Detection

### Usability Evaluation

- Ease of Use
- Clarity of Results
- Recommendation Usefulness
- Trustworthiness
- Learning Effectiveness

---

## 🛠️ Technology Stack

### Frontend

- React.js
- HTML5
- CSS3
- JavaScript

### Backend

- Node.js
- Express.js

### Database

- MongoDB / MySQL

### Machine Learning

- Python
- Scikit-learn
- PyTorch
- Hugging Face Transformers
- CodeBERT

### AI Services

- OpenAI API
- Anthropic API

### Reporting

- PDF Generation Libraries

---

## 📁 Project Structure

```text
secure-code-review-platform/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   └── app.js
│
├── ml-model/
│   ├── dataset/
│   ├── preprocessing/
│   ├── training/
│   ├── evaluation/
│   └── models/
│
├── rule-scanner/
│   ├── rules/
│   └── scanner/
│
├── reports/
│
├── docs/
│
├── tests/
│
└── README.md
```

---

## ⚙️ Installation

### Prerequisites

- Node.js 18+
- Python 3.10+
- MongoDB
- Git

### Clone the Repository

```bash
git clone https://github.com/your-username/secure-code-review-platform.git

cd secure-code-review-platform
```

### Backend Setup

```bash
cd backend

npm install

npm run dev
```

### Frontend Setup

```bash
cd frontend

npm install

npm start
```

### Machine Learning Environment

```bash
cd ml-model

pip install -r requirements.txt
```

---

## 📈 Expected Contributions

- Curated JavaScript/Node.js vulnerability dataset
- ML-based vulnerability detection model
- Rule-based security scanner baseline
- Comparative evaluation of ML, rule-based, and LLM-based detection
- Educational secure coding platform
- AI-assisted vulnerability explanation framework

---

## 🎓 Academic Context

This project is conducted as a Final Year Research Project under the Faculty of Computing, University of Sri Jayewardenepura.

### Research Domains

- Cybersecurity
- Secure Software Development
- Software Quality Assurance
- Machine Learning for Software Engineering
- Static Application Security Testing (SAST)
- Web Application Security

---

## 🔮 Future Improvements

- Support for additional programming languages
- IDE Extensions (VS Code)
- CI/CD Integration
- Real-Time Security Analysis
- Multi-File Project Scanning
- Expanded OWASP Top 10 Coverage
- Fine-Tuned Security Language Models

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Submit a Pull Request

---

## 📄 License

This project is developed for academic and research purposes.

---

## 👨‍💻 Author

**Yasiru De Silva**

Faculty of Computing  
University of Sri Jayewardenepura

Final Year Research Project

---

⭐ If you find this project useful, consider giving it a star.
