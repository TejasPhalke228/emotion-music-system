# Emotion Music System 🎵

An emotion-based music recommendation system that detects a user's facial expression and plays music matching their current mood.

## Overview

Emotion Music System captures facial expressions through a webcam, classifies the detected emotion using a machine learning model, and generates a music playlist suited to that emotion. The project is built as a Flask web application and is configured for deployment on Render.

## Features

- Real-time facial emotion detection via webcam
- Emotion classification across `[N]` emotion categories (e.g., happy, sad, angry, neutral)
- Automatic playlist generation based on the detected emotion
- Web interface built with Flask
- Deployment-ready configuration (`render.yaml`)

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web Framework | Flask |
| Computer Vision | OpenCV |
| ML / Deep Learning | `[e.g., TensorFlow / Keras / scikit-learn]` |
| Face Detection | `[e.g., Haar Cascade / Viola-Jones / MTCNN]` |
| Deployment | Render |

> **Action required:** Confirm the exact ML framework and face detection method used, then update the table above.

## Project Structure
emotion-music-system/
├── Emotion_music_app/ # Main application (app.py, templates, static assets)
├── my-flask-app/ # Secondary Flask app directory
├── render.yaml # Render deployment configuration
└── 10.55041_IJSREM34945.pdf # Associated research paper

text

## Getting Started

### Prerequisites

- Python `[3.x]`
- Webcam access
- `pip`

### Installation

```bash
# Clone the repository
git clone https://github.com/TejasPhalke228/emotion-music-system.git
cd emotion-music-system

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
Action required: If there is no requirements.txt, create one (pip freeze > requirements.txt) and commit it.

Run Locally
bash
cd Emotion_music_app
python app.py
Then open http://localhost:5000 in your browser.

How It Works
The webcam captures a live video frame.

A face detection algorithm locates the face in the frame.

The cropped face is passed to the emotion classification model.

The predicted emotion is mapped to a curated playlist.

The playlist is returned to the frontend and played.



Research Paper
This project is accompanied by the paper:

EmoTunes: Your Emotional Soundtrack — DOI: 10.55041/IJSREM34945

Action required: Confirm you are an author of this paper before listing it here. If you are not, remove this section.

Roadmap
□ Expand emotion categories
□ Add user accounts and listening history
□ Improve model accuracy with a larger training dataset
□ Add a mobile-friendly UI
License
MIT License

Copyright (c) 2026 Tejas Phalke

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Author
Tejas Phalke

GitHub: @TejasPhalke228
