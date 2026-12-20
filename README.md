## Kidus Wondwesen Teshome

I build machine learning systems for messy, real-world input: a webcam at an awkward angle, a fast-moving game broadcast, a voice note recorded at a busy market stall.

Computer vision engineer · M.Sc. Computer Science and Technology, Central China Normal University

### Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Projects

**[InterviewVision AI](https://github.com/Kidusr/InterviewVision-AI)**\
Proctoring for remote interviews from an ordinary webcam. It spots phones, notes and second people, notices when someone else takes the seat or the video is a replayed loop, and learns where the candidate's screen is, so the camera can sit anywhere.\
Python · PyTorch · YOLO11 · MediaPipe · OpenCV

**[Kis Defter](https://github.com/Kidusr/kis-defter)** (ኪስ ደብተር)\
A Telegram bookkeeper for small merchants in Addis Ababa: they record a sale by saying it in Amharic. Whisper-small, fully fine-tuned on 16.8k Amharic clips and quantised to INT8, transcribes the voice note on a plain CPU (16% character error rate on FLEURS); a rule-based parser extracts the item, price and payment method; and the bot tracks customer credit and sends a daily report, dated in the Ethiopian calendar.\
Python · Whisper · Hugging Face Transformers · CTranslate2 · SQLite · Telegram Bot API

**[CourtIntel](https://github.com/Kidusr/courtintel)**\
Turns a single-camera basketball clip into game analytics. It detects and tracks players and the ball, maps them onto a 2D court through a keypoint homography, and measures speed, workload, spacing, court control, possession and passes. The results drive a film room that keeps the video and the tactical court in sync, coach, player and scout views, auto-ranked highlights, and a Streamlit dashboard.\
Python · PyTorch · YOLO · ByteTrack · React · Streamlit

**Classroom engagement detection** (M.Sc. research)\
A Swin Transformer and YOLO detector that reads student presence, facial orientation and engagement from live classroom video, benchmarked against baseline detectors on accuracy and inference speed.\
PyTorch · Swin Transformer · YOLO

[LinkedIn](https://www.linkedin.com/in/kidus-wondwesen-teshome)
