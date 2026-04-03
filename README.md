# go to the terminal and runt he   --->>  streamlit run Filename.py
#AI Resume Screening & Candidate Ranking System

A Streamlit-based web application that ranks resumes based on a given
job description using **TF-IDF Vectorization** and **Cosine
Similarity**.

This tool helps recruiters and HR professionals quickly identify the
most relevant resumes for a job role.

------------------------------------------------------------------------

# Features

->   Upload multiple PDF resumes
->   Enter a job description
->   Automatically extract text from PDFs
->   Calculate similarity score using:
        1.  TF-IDF Vectorizer
        2.  Cosine Similarity
->   Rank resumes from highest to lowest match
->   Display results in a clean table

------------------------------------------------------------------------

# Technologies Used

->   Python 3
->   Streamlit
->   PyPDF2
->   Pandas
->   Scikit-learn

------------------------------------------------------------------------

# 3 Clone the Repository

    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name

Replace with your actual GitHub repository link.

------------------------------------------------------------------------

# 4 Create Virtual Environment (Recommended)

    python3 -m venv venv
    source venv/bin/activate

------------------------------------------------------------------------

# 5. Install Required Dependencies

    # Check Python version
    python3 --version

    # If Python is not installed, install Python
    sudo apt update
    sudo apt install python3 -y

    # Install pip and venv (recommended for managing packages)
    sudo apt install python3-pip python3-venv -y

    # Check pip version
    pip3 --version

    # Create a virtual environment named 'venv'
    python3 -m venv venv

    # Activate the virtual environment
    source venv/bin/activate

    # Install required project libraries
    pip install streamlit PyPDF2 pandas scikit-learn

    # Run the Streamlit application
    streamlit run Resume.py   # replace Resume.py with your actual file name

    # After running, open this URL in your browser
    # http://localhost:8501

------------------------------------------------------------------------

# How It Works

1.  User enters a job description.
2.  User uploads multiple PDF resumes.
3.  The application extracts text from each resume.
4.  TF-IDF converts text into numerical vectors.
5.  Cosine similarity calculates similarity scores.
6.  Resumes are ranked from highest to lowest match.

------------------------------------------------------------------------

# Algorithm Used

## TF-IDF (Term Frequency - Inverse Document Frequency)

Converts text data into numerical feature vectors based on word
importance.

# Cosine Similarity

Measures similarity between job description and resume vectors.

Score Range: - 0 → No match - 1 → Perfect match

------------------------------------------------------------------------

# Project Structure

AI-Resume-Screening/ │ ├── Filename.py ├── README.md ├──
requirements.txt └── venv/ (optional)

------------------------------------------------------------------------

# Future Improvements

->   Support DOCX resume format
->   Display score in percentage format
->   Highlight matched keywords
->   Export ranked results as CSV
->   Deploy on Streamlit Cloud
->   Taking Multiple Resumes from the Folder and selecting Top Scorer
->   Using Bert i want to implement for the better results

------------------------------------------------------------------------

# Contributing

Pull requests are welcome.\
For major changes, please open an issue first to discuss changes.

------------------------------------------------------------------------

# Author

Developed by Mangali Bhuvaneshwari
