# 📚 BookWise AI Recommender

A high-performance, interactive Book Recommender System built with **Flask**, **Tailwind CSS**, and **Native Canvas Particles**. This system provides a premium user experience featuring 3D-tilt effects, glassmorphism UI, and custom fluid background animations.

## 🧠 Technical Architecture: Collaborative Filtering
Unlike simple search engines, this project uses **Collaborative Filtering Based Recommender** to suggest books based on user behavior patterns rather than just genres or keywords.

## ✨ Features
- **Top 50 Selection:** Interactive grid of the world's most acclaimed books.
- **AI Recommendation:** Search for a book to get personalized suggestions.
- **Fluid UI:** Custom Javascript particle engine for a silky-smooth background.
- **Glassmorphism:** Modern, translucent UI components with spring-physics transitions.
- **Responsive Design:** Optimized for mobile, tablet, and desktop viewing.

---

## 🚀 Getting Started

Follow these steps to set up the project on your local machine.

### 1. Clone the Repository
```bash
git clone https://github.com/adarshkumarsingh23724/book_recommender_system.git
cd BOOK_RECOMMENDER SYSTEM
```

### 2.Creating a virtual environment ensures that the project dependencies do not interfere with your global Python installation.

```
python -m venv venv
venv\Scripts\activate

```

### 3.With the virtual environment active, install the required packages:
```
pip install -r requirements.txt
```

### 4.Start the Flask server:
```
python app.py
```
## 🚢 Deployment (Railway)

This project is containerized using **Docker** for easy deployment.

1. **Prerequisites:** A Railway account and the Railway CLI (optional).
2. **Environment Variables:** No special variables needed unless using a custom database.
3. **Deployment:** - Connect your GitHub repo to Railway.
   - Railway will use the `Dockerfile` to install dependencies and run the Gunicorn server.
   - The app will be live at `https://your-project-name.up.railway.app`.

### END

