<p align="center">
  <a href="https://adityastyn-portfolio.vercel.app/#/projects"><img src=".github/assets/banner.svg" alt="MemoraAR" width="100%"></a>
</p>

<p align="center">
  <img src=".github/assets/stack.svg" alt="Python · FastAPI · DeepFace · OpenCV · JavaScript · WebAR" height="36">
</p>

<p align="center">
  <b>MemoraAR</b> — AR memory aid for people living with memory loss: recognises familiar faces and overlays name, relation and a note. FastAPI + DeepFace + WebAR.
  <br><br>
  <a href="https://adityastyn-portfolio.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp; <a href="https://github.com/adityastyn"><b>GitHub</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/aditya-satyanarayanan"><b>LinkedIn</b></a>
</p>

---

<!-- body -->
## Overview

MemoraAR is an assistive AR prototype for people living with memory loss. The browser camera scans the scene every couple of seconds; a **FastAPI** backend uses **DeepFace** to match the face against a small set of known people, and the AR overlay shows **who they are, how they're related and a helpful note** (e.g. *"Your grandson. He brought you lunch yesterday."*), along with time-of-day orientation.

## How it works

```
Camera (WebAR page) ──frame──► POST /recognize (FastAPI)
                                  │  DeepFace match vs known_faces/
                                  ▼
                       name · relation · note ──► AR info card
```

## Run locally

```bash
cd backend
python -m venv venv && venv\Scripts\activate     # or: source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload                        # http://127.0.0.1:8000
```

Then open `index.html` in a browser (allow camera access).

## Adding people

Put a clear, front-facing photo in `backend/known_faces/<Name>.jpeg` and add the person's relation and note to `FAMILY_DATABASE` in `backend/main.py`.

> Use photos only with the consent of the people in them.
<!-- /body -->

---

<p align="center">
  <a href="https://adityastyn-portfolio.vercel.app"><img src=".github/assets/footer.svg" alt="Aditya Satyanarayanan · portfolio" width="100%"></a>
</p>
