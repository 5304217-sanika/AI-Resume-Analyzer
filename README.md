# AI Resume Analyzer:
An AI-powered Resume Analyzer built using Python and Machine Learning that helps job seekers evaluate their resumes, identify missing skills, and discover suitable job roles based on their skill set.

## Project Overview:
The AI Resume Analyzer is a web-based application that analyzes resumes uploaded in PDF format. It extracts relevant information, identifies technical skills, highlights missing skills, and matches the resume with suitable job profiles using Natural Language Processing (NLP) and Machine Learning techniques.

The goal of this project is to simplify resume evaluation and help candidates understand how well their skills align with different career opportunities.

## Features:
- 📄 Upload and analyze resumes in PDF format
- 🧠 Automated skill extraction from resumes
- 🎯 Identify missing or relevant skills
- 💼 Match resumes with suitable job roles
- 📊 Calculate job matching scores
- 🔍 Analyze skill compatibility with different career profiles
- 🌐 Interactive web interface using Streamlit

## Technologies Used:
- **Python** – Core programming language
- **Streamlit** – Web application development
- **PyPDF2** – PDF text extraction
- **Scikit-learn** – Machine Learning and text analysis
- **Pandas** – Data processing
- **TF-IDF** – Text feature extraction
- **Cosine Similarity** – Resume and job profile matching

## How It Works:
1. User uploads a resume in PDF format.
2. The application extracts text from the resume.
3. Relevant skills and keywords are identified.
4. Extracted skills are compared with predefined job role requirements.
5. TF-IDF and Cosine Similarity techniques are used to calculate matching scores.
6. The application displays suitable job roles, matching percentages, and missing skills.

## Installation & Setup:
### 1. Clone the Repository
```bash
git clone https://github.com/your-username/AI-Resume-Analyzer.git
```
### 2. Navigate to the Project Directory
```bash
cd AI-Resume-Analyzer
```
### 3. Install Dependencies
```bash
pip install streamlit PyPDF2 pandas scikit-learn
```
### 4. Run the Application
```bash
streamlit run app.py
```
## Project Objectives:
- Automate resume skill analysis
- Identify skill gaps in job applications
- Recommend suitable job roles
- Help candidates understand their job compatibility
- Demonstrate practical applications of NLP and Machine Learning

## Future Enhancements:
- Integration with real-time job listings
- Advanced NLP-based skill extraction
- Resume improvement suggestions
- ATS compatibility analysis
- Support for multiple resume formats
- Personalized learning recommendations for missing skills
