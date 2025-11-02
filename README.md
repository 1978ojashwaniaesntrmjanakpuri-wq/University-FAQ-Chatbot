# 🏫 University FAQ Chatbot

An NLP-based chatbot designed to answer student queries related to **university information** such as admissions, fees, hostel, exams, timetable, and more.

---

## 🎯 **Project Overview**

This chatbot uses **Natural Language Processing (NLP)** techniques to understand and respond to frequently asked questions (FAQs).  
It compares user queries to a pre-existing dataset using **TF-IDF vectorization** and **cosine similarity** to find the most relevant answer.

---

## ⚙️ **Tech Stack**

| Component | Technology |
|------------|-------------|
| Programming Language | Python |
| Libraries | NLTK, spaCy, Scikit-learn, Pandas, NumPy |
| Platform | Google Colab |
| Dataset | Custom CSV with 100+ FAQ pairs |

---

## 🧩 **Workflow**

1. **Dataset Creation**  
   - Created a dataset (`university_faq.csv`) with 100+ question–answer pairs.  

2. **Text Preprocessing**  
   - Tokenization, stopword removal, and lemmatization using NLTK and spaCy.  

3. **TF-IDF Vectorization**  
   - Converted cleaned text into numerical vectors.  

4. **Cosine Similarity**  
   - Calculated similarity between user queries and dataset questions.  

5. **Chatbot Response**  
   - Returned the best-matching answer dynamically.

---

## 📊 **Example Interaction**

You: What is the hostel fee?
Chatbot: The hostel fee is ₹30,000 per year including mess charges.

You: When will exams start?
Chatbot: Semester exams are usually held in December and May.

You: How can I apply for admission?
Chatbot: You can apply online through the university admission portal at admission.university.edu.

yaml
Copy code

---

## 🧾 **Project Structure**

📂 University_FAQ_Chatbot
┣ 📜 University_FAQ_Chatbot.ipynb # Main Colab notebook
┣ 📜 university_faq.csv # Custom dataset (100+ Q&A)
┣ 📜 faq_preprocessed.csv # Cleaned dataset
┣ 📜 requirements.txt # Required dependencies
┣ 📜 .gitignore # Ignored files and folders
┗ 📜 README.md # Project documentation

yaml
Copy code

---

## 🚀 **How to Run**

1. Open the notebook in **Google Colab**.  
2. Upload your dataset `university_faq.csv`.  
3. Run all cells sequentially (Shift + Enter).  
4. In the chatbot section, type your query and get responses instantly!  
5. Type `bye` to exit the chatbot.

---

## 🧠 **Concepts Used**
- Natural Language Processing (NLP)
- Tokenization, Stopword Removal, Lemmatization
- TF-IDF Vectorization
- Cosine Similarity
- Query Matching and Response Retrieval

---

## 🌟 **Future Enhancements**

- Replace TF-IDF with **BERT embeddings** for semantic similarity.  
- Add a **Flask / Streamlit** web interface.  
- Support **multi-language queries**.  
- Integrate **feedback collection** for continuous improvement.  
- Deploy on **Telegram / Web Portal**.

---

## 👩‍💻 **Author**
**Ojashwani Rao**  
Bachelor of Computer Applications  
School of Engineering & Technology  

---

## 📅 **Submission Details**
**Project Title:** University FAQ Chatbot  
**Course:** NLP (Natural Language Processing)  
**Instructor:** Mr. Sahil Singh  

---