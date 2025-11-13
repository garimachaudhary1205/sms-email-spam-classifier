# 📱 SMS & Email Spam Classifier

An intelligent **machine learning project** that classifies SMS and email messages as **Spam** or **Not Spam (Ham)** using **Natural Language Processing (NLP)** and **scikit-learn**.

---

## 🚀 Features
- 🧠 Machine Learning model trained using TF-IDF and Naive Bayes / Logistic Regression  
- 🧹 Text preprocessing (cleaning, stopword removal, stemming)  
- 💬 Works for both SMS and Email text inputs  
- 📊 Simple **Streamlit web interface** for predictions  
- 📈 High accuracy and easy to extend  

---

## 🧰 Tech Stack

| Component | Technology |
|------------|-------------|
| Language | Python |
| ML Library | scikit-learn |
| NLP | NLTK, re, string |
| Web App | Streamlit |
| Data Handling | pandas, numpy |
| Visualization | matplotlib, seaborn (optional) |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone this repository
```bash
git clone https://github.com/garimachaudhary1205/sms-email-spam-classifier.git
cd sms-email-spam-classifier


Create a virtual environment
python3 -m venv venv
source venv/bin/activate   # For macOS/Linux
# or
venv\Scripts\activate      # For Windows

Install dependencies
pip install -r requirements.txt

Run the Streamlit app
streamlit run app.py

📂 Project Structure

sms-email-spam-classifier/
│
├── app.py                    # Streamlit app
├── model.pkl                 # Trained ML model
├── vectorizer.pkl            # TF-IDF vectorizer
├── data/                     # Dataset files (e.g., spam.csv)
├── notebooks/                # Jupyter notebooks for exploration
├── requirements.txt          # Dependencies
├── README.md                 # Project documentation
└── utils.py (optional)       # Helper functions

📊 Example
Input	Prediction
"Congratulations! You won a free trip to Paris. Click here!"	🚫 Spam
"Hey, are you free for a call tomorrow?"	✅ Not Spam

🔮 Future Improvements

Integrate Gmail API for real-time email scanning

Deploy app on cloud (Heroku, AWS, or Streamlit Cloud)

Use deep learning models like LSTM or BERT

👩‍💻 Author

Garima Chaudhary
📧 garimachaudhary1205@gmail.com

💻 GitHub Profile
