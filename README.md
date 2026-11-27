# Vision Warriors

**Winner, 2025 Congressional App Challenge — Texas 14th Congressional District**

Vision Warriors is an accessibility application designed for visually impaired users that combines real-time computer vision, optical character recognition (OCR), and text-to-speech audio feedback.

## Features
- **Real-Time Object & Color Detection:** Identifies surrounding objects and dominant colors from live camera feeds.
- **Document & PDF Reader:** Extracts text from images and PDFs using OCR and reads content aloud via text-to-speech.
- **Interactive Interface:** Built with Streamlit and desktop UI components for rapid, hands-free accessibility.

## Tech Stack
- **Languages:** Python
- **Computer Vision & ML:** OpenCV, scikit-learn, Pillow (PIL)
- **OCR & Audio:** PyTesseract, pyttsx3 / gTTS
- **Frontend:** Streamlit, Tkinter

## Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd VisionWarriors
   ```
2. Install dependencies (ensure [Tesseract OCR](https://github.com) is installed on your system):
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   streamlit run app.py
   ```
