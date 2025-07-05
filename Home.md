# 🎤 Mock Interview App

A full-stack web application that conducts **mock interviews** by analyzing resumes, generating domain-specific questions, and evaluating spoken or written answers using **NLP** and **AI-based speech transcription**.

---

## 🚀 Features

- ✨ Upload and analyze resumes (PDF)
- 🧠 Skill extraction using NLP
- ❓ Domain-specific question generation
- 🎙️ Answer questions via audio or text
- 🤖 AI evaluation:
  - Grammar scoring
  - Filler word and stopword analysis
  - Sentiment and fluency analysis
- 📊 Detailed feedback dashboard
- 🗃️ Stores sessions and results in MongoDB

---

## 🛠️ Tech Stack

**Frontend:** React.js  
**Backend:** Flask (Python)  
**Database:** MongoDB (Cloud via Atlas)  
**NLP Tools:** spaCy, NLTK, TextBlob  
**Speech-to-Text:** OpenAI Whisper  
**File Handling:** PyPDF2 (for PDF parsing)  
**Styling:** Tailwind CSS / Custom CSS  
**API Integration:** Axios (React), Flask-RESTful  
**Others:** JWT (auth), dotenv, Flask-CORS  

---

## 📂 Folder Structure

MockInterviewApp/
├── backend/
│ ├── app.py # Flask server
│ ├── audio_transcriber.py # Whisper integration
│ ├── response_analyzer.py # NLP evaluation logic
│ ├── qstns.xlsx # Excel-based question bank
│ ├── utils.py # Helper functions
│ ├── .env # Environment config
├── frontend/
│ └── (React app files here)
└── README.md

yaml
Copy
Edit

---

## 🔧 Setup Instructions

### 🔙 Backend Setup (Flask)

```bash
# Clone the repository
git clone https://github.com/SANDIRIAMULYA/MockInterview.git
cd MockInterview/backend

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # For Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create a .env file and add:
# MONGO_URI=your_mongodb_connection_string
touch .env

# Run the Flask server
python app.py
💻 Frontend Setup (React)
bash
Copy
Edit
cd ../frontend

# Install dependencies
npm install

# Start the React app
npm start
📋 Environment Variables
Create a .env file inside /backend/ folder with:

env
Copy
Edit
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/mockinterview
🧪 API Endpoints
Route	Method	Description
/signup	POST	Register a new user
/login	POST	Login with user credentials
/upload-resume	POST	Extract skills from resume
/get-questions	POST	Generate questions from skills
/analyze-text	POST	Evaluate typed response with NLP
/transcribe	POST	Convert audio to text using Whisper
/complete-interview	POST	Save and summarize user interview

📸 Screenshots
📤 Upload Resume
<img src="https://github.com/SANDIRIAMULYA/MockInterview/blob/8d266795059f59a1c94a0ea520251ca27fda1b04/Screenshot%202025-05-02%20001619.png?raw=true" width="600"/>
🎙️ Interview in Progress
<img src="https://github.com/SANDIRIAMULYA/MockInterview/blob/8d266795059f59a1c94a0ea520251ca27fda1b04/Screenshot%202025-05-02%20002042.png?raw=true" width="600"/>
📋 Feedback & Review
<img src="https://github.com/SANDIRIAMULYA/MockInterview/blob/8d266795059f59a1c94a0ea520251ca27fda1b04/Screenshot%202025-05-02%20002603.png?raw=true" width="600"/> <img src="https://github.com/SANDIRIAMULYA/MockInterview/blob/8d266795059f59a1c94a0ea520251ca27fda1b04/Screenshot%202025-05-02%20002623.png?raw=true" width="600"/>


🙏 Acknowledgements

OpenAI Whisper

spaCy

MongoDB Atlas

React

Flask

