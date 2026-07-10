# 🎓 AI Career Navigator

AI Career Navigator is an integrated **AI-powered placement preparation platform** designed to streamline and enhance the campus placement experience for **students, Training and Placement Officers (TPOs), and recruiters**.

The platform provides advanced modules for **resume building, aptitude testing, DSA assessments, AI-proctored interviews, resume ATS scoring, and performance analytics**, helping students become industry-ready.

---

## 📌 Project Overview

AI Career Navigator is a full-stack AI ecosystem that combines Artificial Intelligence, Machine Learning, Computer Vision, and Web Technologies to improve placement preparation and evaluation.

The platform consists of:

- 👨‍🎓 Student Portal
- 🧑‍🏫 TPO Dashboard
- 🏢 Recruiter Dashboard
- 🧾 Resume Builder & ATS Analyzer
- 💻 Coding Assessment Platform
- 🎙️ AI Interview Evaluation System
- 📊 Performance Analytics Dashboard

---

# 🚀 Features

## 👨‍🎓 Student Portal

### 📊 Aptitude Test
- Timed logical reasoning tests
- Automatic scoring system
- Face recognition-based proctoring

### 📈 Aptitude Analysis Dashboard
- Topic-wise performance analysis
- Accuracy and speed tracking
- Strength and improvement analysis

### 💻 DSA Coding Test
- Real-time coding environment
- Question tracking
- Attempt logging

### 📉 DSA Performance Dashboard
- Score monitoring
- Improvement history
- Coding accuracy analysis

### 🎙️ AI-Proctored Mock Interviews
- Webcam-based interviews
- Attention tracking
- Facial expression monitoring
- AI-based interview evaluation

### 🧾 Resume Builder
- Create structured professional resumes
- Download resume documents

### 📄 Resume ATS Scoring
- Resume keyword analysis
- ATS compatibility scoring
- Skill matching

### 📢 Announcements
- Placement updates
- Internship notifications

### 🙍 Student Profile
- Manage academic details
- Track individual performance


---

# 🧑‍🏫 TPO & Recruiter Dashboard

Features include:

- 📊 Monitor student placement readiness
- 📋 Post jobs, internships, and announcements
- 📈 Analyze aptitude, coding, and interview performance
- 📤 Export performance reports


---

# 🛡️ AI Face Recognition Proctoring

The platform includes AI-based monitoring features:

- Real-time webcam face detection
- Face tracking
- Multiple face detection alerts
- User attention monitoring
- Facial expression analysis during interviews


---

# 🏗️ System Architecture

```
              Students / TPO / Recruiters
                         |
                         |
                 Frontend Layer
              HTML | CSS | Streamlit
                         |
                         |
                Backend Services
              Python | Node.js
                         |
                         |
                AI Processing Layer
 OpenCV | TensorFlow | scikit-learn | face_recognition
                         |
                         |
                    Database
                     MongoDB
```

---

# 📸 Screenshots

Add your screenshots inside the `screenshots` folder.

Example:

### Student Dashboard

![Student Dashboard](screenshots/student-dashboard.png)


### Resume ATS Analysis

![Resume ATS](screenshots/resume-ats.png)


### AI Mock Interview

![AI Interview](screenshots/mock-interview.png)


### Analytics Dashboard

![Analytics](screenshots/analytics.png)


---

# 🧠 Tech Stack


| Layer | Technologies |
|------|--------------|
| Frontend | HTML, CSS, Streamlit |
| Backend | Python, Node.js |
| AI/ML | OpenCV, TensorFlow, scikit-learn, face_recognition |
| Database | MongoDB |


### Technologies Used

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)


---

# 🛠️ How to Run Locally


## Prerequisites

Install:

✅ MongoDB

Download:
https://www.mongodb.com/try/download/community


✅ Node.js

Download:
https://nodejs.org/en/download/


---

# 🔐 API Configuration

To enable AI-powered features such as interview feedback and resume scoring using Gemini AI:

1. Generate Gemini API Key:

https://aistudio.google.com/app/apikey


2. Add the API key:

```
GEMINI_API_KEY=your_api_key_here
```


Files:

```
MockInter/.env

ResumeATS/.env
```


⚠️ Do not expose API keys publicly.


---

# ▶️ Running the Project


## Clone Repository

```bash
git clone https://github.com/ThrithiReddy/AI-Career-Navigator.git

cd AI-Career-Navigator
```


## Start Node.js Server

```bash
node server.js
```


## Run Streamlit Modules


### Aptitude Test

```bash
cd Aptitude

streamlit run AptiApp.py
```


### Aptitude Dashboard

```bash
streamlit run InteractiveDashboard.py
```


### DSA Coding Test

```bash
cd ../CodingPract

streamlit run DSA_app_db.py
```


### DSA Dashboard

```bash
streamlit run DSA_dash.py
```


### AI Mock Interview

```bash
cd ../MockInter

streamlit run app.py
```


### Resume Builder & ATS

```bash
cd ../ResumeATS

streamlit run app.py
```


Open:

```
index.html
```

in your browser.


---

# 🎥 Demo

Demo video coming soon.

(Add your YouTube/Drive demo link here)


---

# 📈 Future Enhancements

- Regional language support
- Gamified assessments with leaderboards
- Real-time placement drive tracking
- Admin dashboard
- Email/SMS notification integration
- Mobile application support


---

# 👩‍💻 Developer

**Marri Thrithi Reddy**

Computer Science Engineering Student


GitHub:
https://github.com/ThrithiReddy


LinkedIn:
https://www.linkedin.com/in/thrithi-reddy-56327527b


---

# 🪪 License

This project is licensed under the MIT License.