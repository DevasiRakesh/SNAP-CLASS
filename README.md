# SnapClass

SnapClass is an AI-powered classroom attendance system built with `Python` and `Streamlit`. It enables teachers to manage subjects, capture attendance through biometric recognition, and review attendance records, while students can self-enroll, log in using facial recognition, and track their attendance history.

## Key Features

- Teacher dashboard for subject creation, attendance capture, and attendance record review
- Student portal for enrollment, voice-enabled registration, and attendance tracking
- Face recognition attendance using `dlib`, `face_recognition_models`, and `scikit-learn`
- Optional voice-based attendance registration using `Resemblyzer` and `librosa`
- Supabase backend integration for secure user, student, subject, enrollment, and attendance storage
- Streamlit UI with separate teacher and student workflows for a simple classroom experience

## Project Structure

- `app.py` - Streamlit entry point and page routing
- `src/screens/` - Teacher, student, and home screens
- `src/components/` - Reusable UI dialogs and screen components
- `src/pipelines/` - Face and voice AI processing pipelines
- `src/database/` - Supabase database integration and authentication helpers
- `src/ui/` - Base layout and styling utilities

## Tech Stack

- Python
- Streamlit
- Supabase
- NumPy
- Pandas
- dlib
- `face_recognition_models`
- scikit-learn
- Pillow
- bcrypt
- librosa
- resemblyzer

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/DevasiRakesh/SNAP-CLASS.git
   cd SNAP-CLASS
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure Supabase secrets with Streamlit:
   - Add `SUPABASE_URL` and `SUPABASE_KEY` to `streamlit.toml` or use `st.secrets` through `secrets.toml`

   Example `secrets.toml`:
   ```toml
   [general]
   email = "your-email@example.com"

   [secrets]
   SUPABASE_URL = "https://your-supabase-url.supabase.co"
   SUPABASE_KEY = "your-service-role-or-anon-key"
   ```

4. Run the app:
   ```bash
   streamlit run app.py
   ```

## Usage

- Open the app in your browser.
- Choose either the Teacher or Student portal from the home screen.
- Teachers can create subjects, add classroom photos, and run AI attendance scans.
- Students can register using face capture and optional voice enrollment, then log in using FaceID.

## Notes

- The app uses Supabase collections for `teachers`, `students`, `subjects`, `subject_students`, and `attendance_logs`.
- Facial recognition is based on embeddings and a support vector machine classifier.
- Voice attendance is optional and works through audio embedding similarity.

## License

This repository is available for learning and development purposes.
