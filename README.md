# Skill Mentor

Skill Mentor is a responsive AI-powered interview preparation platform built with Flask. It helps users practice HR, technical, behavioral, and resume-based interviews while receiving AI-generated feedback, tracking progress, and viewing analytics and badges.

## Features

- User authentication and password recovery
- Interview modes for HR, technical, behavioral, and resume-based questions
- AI-generated interview questions and feedback
- Voice input for answering questions
- Interview history and detailed result review
- Analytics dashboard and leaderboard
- Badge and certificate generation
- Mobile-friendly and responsive UI

## Tech Stack

- Python
- Flask
- SQLite
- Google Gemini AI
- ReportLab
- HTML/CSS/JavaScript

## Project Structure

- app.py - Main Flask application and route handlers
- templates/ - HTML templates for the web app
- static/ - CSS, JavaScript, and images
- uploads/ - Resume and generated files
- requirements.txt - Python dependencies

## Installation

1. Clone the repository
2. Create and activate a virtual environment
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
4. Run the app
   ```bash
   python app.py
   ```
5. Open http://127.0.0.1:5000 in your browser

## Environment Variables

The app uses environment variables for optional configuration such as Google authentication and the Gemini API key. You can define them in a `.env` file if needed.

## Notes

- The project includes a responsive layout designed for desktop, tablet, and mobile devices.
- A local SQLite database file is created automatically when the app starts.
