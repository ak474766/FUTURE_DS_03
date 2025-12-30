# 🎓 College Event Feedback Analysis – Data Science & Analytics (Task 3)

## 📌 Project Overview
This project focuses on analyzing **student feedback collected after college events** using **Data Science and Analytics techniques**. The goal is to convert raw survey responses into **actionable insights** that can help improve **educational quality, teaching effectiveness, and overall campus life**.

The project demonstrates practical application of **Natural Language Processing (NLP)**, **statistical analysis**, **correlation analysis**, and **data visualization** on real-world educational data :contentReference[oaicite:0]{index=0}.

---

## 🎯 Project Objectives
- Analyze student satisfaction survey data
- Understand overall **event and teaching quality**
- Perform **sentiment analysis** on textual feedback
- Validate the relationship between **ratings and sentiment**
- Compare feedback across **event types (Workshops vs Seminars)**
- Provide **data-driven recommendations** for improvement

---

## 📂 Dataset Description
The dataset (`Student_Satisfaction_Survey.csv`) contains structured feedback from students across multiple academic programs. Each record includes:
- Survey Question ID  
- Total Feedback Given  
- Total Confirmed Responses  
- Rating (1–5 scale)  
- Average Percentage Score  
- Course Name  
- Course Type / Category  
- Student Feedback (Text)

---

## 🛠 Tools & Technologies Used
- Google Colab  
- Python  
- pandas & NumPy (Data Cleaning & Analysis)  
- matplotlib & seaborn (Data Visualization)  
- TextBlob (Sentiment Analysis – NLP)  
- WordCloud (Text Visualization)

---

## 🔍 Data Analysis Methodology

### 🔹 Step 1: Data Cleaning & Preparation
- Imported required Python libraries
- Loaded and inspected the dataset
- Handled missing values and empty comments
- Prepared textual data for NLP processing

---

### 🔹 Step 2: Exploratory Data Analysis (EDA)
- Response rate analysis per program
- Average rating analysis per event
- Rating distribution visualization
- Identification of highly rated and low-rated events

---

### 🔹 Step 3: Sentiment Analysis (NLP)
- Created a custom sentiment function using TextBlob
- Classified feedback into:
  - Positive 😊
  - Neutral 😐
  - Negative 😠
- Visualized sentiment distribution using bar charts

---

### 🔹 Step 4: Correlation Analysis (Rating vs Sentiment)
- Converted sentiment categories into numerical values
- Calculated correlation between ratings and sentiment scores
- Visualized the relationship using a **heatmap**
- Validated the hypothesis:  
  **“Higher ratings are associated with more positive feedback.”**

---

### 🔹 Step 5: Type Analysis (Workshop vs Seminar)
- Grouped data by course/event type
- Compared average ratings across event types
- Analyzed sentiment distribution by course name
- Visualized insights using bar charts

---

## 📊 Key Insights & Results
- Strong positive correlation between **ratings and sentiment**
- Workshops generally received **higher ratings** than seminars
- Majority of feedback was **positive**, indicating good overall satisfaction
- Teaching quality and learning process were the most frequently mentioned themes

---

## ☁ Word Cloud Analysis
- Visualized most frequent words from student feedback
- Highlighted dominant themes such as:
  - Teaching
  - Learning Process
  - Faculty Support
  - Classroom Experience

---

## 🧠 Executive Summary
- **Total Responses Analyzed:** 580  
- **Courses Analyzed:** 29  
- **Average Rating:** 3.84 / 5  
- **Positive Sentiment:** 35%  

The analysis provides a clear, data-backed understanding of student satisfaction and learning experience.

---

## 📌 Strategic Recommendations
- Improve teaching quality through regular feedback loops
- Enhance workshop-based learning experiences
- Use sentiment analysis quarterly to monitor student satisfaction
- Focus improvement efforts on low-rated courses
- Leverage NLP insights for continuous academic enhancement

---

## 🚀 Use Cases
- College & University Feedback Analysis  
- Academic Quality Improvement  
- Data Science Internship Projects  
- NLP & Sentiment Analysis Portfolio Projects  

---

## 👤 Author
**Armaan Kachhhawa**  
Future Intern – Data Science & Analytics  
Task 3 Completed
