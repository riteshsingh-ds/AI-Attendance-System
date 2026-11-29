# SnapClass – AI-Powered Smart Attendance System

**Making Attendance Faster Using AI**

SnapClass is a smart attendance management platform designed to simplify classroom attendance through separate teacher and student interfaces, login-based navigation, and join-code-based student enrollment.

## 🚀 Key Features

- **Teacher Portal:** Dedicated interface for teachers.
- **Student Portal:** Separate student interface.
- **Home Screen:** Entry point for the application.
- **Join Code Enrollment:** Students can join using a shared enrollment code.
- **Automatic Enrollment Dialog:** Supports enrollment through a join-code URL.
- **Streamlit Interface:** Simple, interactive web application.

## 🛠️ Tech Stack

- Python
- Streamlit
- Streamlit Session State
- Python Modular Architecture

## 📂 Project Structure

```text
SnapClass/
│
├── app.py
├── src/
│   ├── screens/
│   │   ├── home_screen.py
│   │   ├── teacher_screen.py
│   │   └── student_screen.py
│   │
│   └── components/
│       └── dialog_auto_enroll.py
│
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd SnapClass
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the environment**

Windows:
```bash
venv\Scripts\activate
```

Linux/macOS:
```bash
source venv/bin/activate
```

**4. Install dependencies**

```bash
pip install streamlit
```

Install any additional dependencies required by the project modules.

**5. Run the application**

```bash
streamlit run app.py
```

## 🔄 Application Workflow

1. Open the SnapClass application.
2. Access the home screen.
3. Navigate to the Teacher or Student interface.
4. Students can access enrollment through a join code.
5. The application handles navigation using Streamlit session state.

## 🎯 Project Objective

The objective of SnapClass is to make classroom attendance management faster, simpler, and more organized through a digital attendance platform.

## 🔮 Future Enhancements

- AI-powered face recognition attendance.
- Real-time attendance monitoring.
- QR-code-based attendance.
- Attendance reports and analytics.
- Student attendance history.
- Admin dashboard.
- Secure authentication and role management.

## 👨‍💻 Author

**Ritesh Kumar Singh**

CSE (Data Science) Student  
Technocrats Institute of Technology, Bhopal

**Interests:** Data Science | Artificial Intelligence | Machine Learning | Python

---

⭐ If you find this project interesting, consider giving the repository a star!
