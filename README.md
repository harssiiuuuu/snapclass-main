# SnapClass — Making Attendance Faster Using AI

**AI-assisted classroom attendance using computer vision, speaker recognition and QR-based enrollment.**

SnapClass is a classroom attendance management application designed to reduce manual roll calls. Teachers can capture or upload classroom photographs, or record a voice roll call, to generate attendance results for enrolled students. Students register their biometric profiles, join subjects and track their attendance from a personal dashboard.

## Live Demo & Repositories

| Component | Live application | Source code |
| --- | --- | --- |
| Main attendance application | [Launch SnapClass](https://snapclass--ai-main.streamlit.app/) | [snapclass-main](https://github.com/harssiiuuuu/snapclass-main) |
| Product landing page | [Explore SnapClass](https://sc-landing-page-rma-cf.vercel.app/) | [sc-landing-page](https://github.com/harssiiuuuu/sc-landing-page) |

## Key Features

### Teacher Portal
- Teacher registration and username/password login with bcrypt password hashing.
- Create subjects with a subject code, name and section.
- Share subject codes, enrollment links and generated QR codes.
- Capture classroom photographs through a camera or upload multiple JPG, JPEG or PNG images.
- Run face-based attendance or record a sequential voice roll call.
- Review proposed present/absent results and confirm or discard before saving.
- View historical attendance summaries grouped by subject and session.

### Student Portal
- Face-based login with single-face detection and new-student registration.
- Optional voice enrollment for speaker-based attendance.
- Join subjects using a manual subject code or QR/enrollment link.
- View enrolled subjects and total/attended class counts.
- Unenroll from subjects.

## How It Works

```mermaid
flowchart TD
    L["Flask landing page"] --> A["Streamlit application"]
    A --> T["Teacher portal"]
    A --> S["Student portal"]
    S --> R["Face registration and optional voice enrollment"]
    S --> E["Join subject via code or QR link"]
    T --> C["Create subject and share enrollment code"]
    T --> P["Capture or upload classroom photos"]
    T --> V["Record classroom voice roll call"]
    P --> F["Face detection and embedding matching"]
    V --> B["Audio segmentation and speaker matching"]
    F --> M["Compare detections with subject roster"]
    B --> M
    M --> Q["Teacher reviews results"]
    Q -->|Confirm| D[("Supabase attendance logs")]
    D --> H["Teacher summaries and student attendance counts"]
    R --> DB[("Student biometric profiles")]
    E --> DB2[("Subjects and enrollment records")]
    C --> DB2
    DB --> F
    DB --> B
    DB2 --> M
```

## AI / ML Implementation

| Pipeline | Implementation |
| --- | --- |
| Face detection | dlib frontal-face detector and facial landmark predictor |
| Face recognition | Pretrained dlib model generates 128-dimensional face descriptors |
| Classification | scikit-learn linear Support Vector Classifier (SVC), using registered student embeddings |
| Face matching | Euclidean distance threshold of 0.6 for accepting a candidate match |
| Audio preprocessing | Librosa resamples audio to 16 kHz, splits non-silent segments and skips segments shorter than 0.5 seconds |
| Speaker recognition | Resemblyzer VoiceEncoder produces speaker embeddings; dot-product similarity is compared against a default threshold of 0.65 |
| Attendance | Recognized identities are matched against the selected subject's enrollment roster; unmatched enrolled students are marked absent in the proposed result, which is reviewed before database insertion |

The two recognition modes are separate alternatives, not a combined face-and-voice authentication requirement. Face models and the voice encoder use pretrained representations; the face classifier learns from enrolled student profiles. Thresholds above are code-level settings, not validated accuracy metrics.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Application | Python, Streamlit |
| Computer vision | dlib (dlib-bin), face_recognition_models, Pillow |
| Machine learning | scikit-learn, NumPy |
| Audio AI | Resemblyzer, Librosa |
| Database | Supabase, PostgreSQL |
| Data processing | Pandas |
| Password hashing | bcrypt |
| QR generation | Segno |
| Product website | Flask, Jinja templating, HTML, CSS |
| Deployment | Streamlit Community Cloud, Vercel |

## Database Design

The application uses the Supabase Python client to access five main tables:

| Table | Purpose |
| --- | --- |
| `teachers` | Teacher account details and hashed passwords |
| `students` | Student profiles, face embeddings and optional voice embeddings |
| `subjects` | Subject code, name, section and teacher association |
| `subject_students` | Mapping between students and enrolled subjects |
| `attendance_logs` | Student ID, subject ID, session timestamp and present/absent status |

## Project Structure

### Main application

```text
snapclass-main/
├── app.py                          # Entry point, session routing and join links
├── requirements.txt                # Application dependencies
├── .gitignore
└── src/
    ├── screens/
    │   ├── home_screen.py
    │   ├── student_screen.py
    │   └── teacher_screen.py
    ├── pipelines/
    │   ├── face_pipeline.py        # Face embeddings and student classification
    │   └── voice_pipeline.py       # Audio preprocessing and speaker recognition
    ├── database/
    │   ├── config.py               # Supabase client configuration
    │   └── db.py                   # Database operations
    ├── components/
    │   ├── dialog_add_photo.py
    │   ├── dialog_attendance_results.py
    │   ├── dialog_auto_enroll.py
    │   ├── dialog_create_subject.py
    │   ├── dialog_enroll.py
    │   ├── dialog_share_subject.py
    │   ├── dialog_voice_attendance.py
    │   ├── header.py
    │   ├── footer.py
    │   └── subject_card.py
    └── ui/
        └── base_layout.py          # Shared styling
```

### Landing page

```text
sc-landing-page/
├── app.py                          # Flask route serving the landing page
├── requirements.txt                # Flask dependency
├── templates/
│   └── index.html                  # Product overview, features and user journeys
└── static/
    ├── css/
    │   └── styles.css              # Branding and responsive layouts
    └── img/
        ├── app_logo.png
        ├── logo.png
        └── demo/                   # Teacher and student workflow screenshots
```

The landing page is an independent Flask application, not the backend for attendance processing. It presents SnapClass features, illustrated teacher/student journeys and links to the deployed Streamlit application.

## Configuration & Development Notes

- The Streamlit application expects `SUPABASE_URL` and `SUPABASE_KEY` in Streamlit secrets. Do not commit actual credentials.
- The required database tables, relationships and access policies must be configured in Supabase; schema migrations are not included in the current repository.
- Camera and microphone access are required for the corresponding biometric workflows.
- Installation and end-to-end recognition accuracy have not been documented or benchmarked in this repository.
- SnapClass is an educational project. Biometrics are sensitive personal data; obtain consent, restrict access, define retention policies and validate recognition performance before using it in a real classroom.

## Future Improvements

- Validate face and speaker recognition with representative evaluation data.
- Improve handling of recognition errors, multiple subjects and voice recordings.
- Add liveness checks and alternatives for users who cannot enroll biometrically.
- Strengthen database access policies, logging and biometric privacy controls.
- Add CSV export and richer attendance analytics.
- Provide reproducible dependency versions, database migrations and automated tests.

## Author

**Harsh Yadav**  
Computer Science Engineering — Artificial Intelligence & Machine Learning

[GitHub Profile](https://github.com/harssiiuuuu)
