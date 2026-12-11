<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Ravitej Hegde: software engineer, AI/ML and full-stack. Built and run CVisify, a live resume SaaS with real payments. Trained YOLO models for real-time object detection. MCA 2026, open to engineering roles." width="100%">
</picture>

I like owning a product from end to end: the code, the server it runs on, the payments, and the e-mails from the people who use it.
Most of my work is in Python, on two sides: computer vision and machine learning, and full-stack web apps that real people pay for.

<p>
  <a href="https://www.linkedin.com/in/ravitej-hegde-b00562283/"><img src="https://img.shields.io/badge/LinkedIn-Ravitej%20Hegde-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn: Ravitej Hegde"></a>
  <a href="mailto:hegderaviteja21@gmail.com"><img src="https://img.shields.io/badge/Email-hegderaviteja21%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email: hegderaviteja21@gmail.com"></a>
  <a href="https://www.cvisify.com/"><img src="https://img.shields.io/badge/Live%20product-cvisify.com-2F54EB?style=flat-square" alt="Live product: cvisify.com"></a>
</p>

## CVisify

<a href="https://ravitejhegde.github.io/cvisify/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/cvisify-studio-dark.webp">
    <img src="assets/cvisify-studio-light.webp" alt="CVisify tailoring my own resume to a Machine Learning Engineer job: changed lines marked in green, the job match rising from 68% to 75% after I confirmed Docker." width="100%">
  </picture>
</a>

**A web app that tailors a Word resume to one job description without breaking its layout.** You upload your `.docx`, paste the job,
tap only the skills you really have, check every changed line, and download Word or PDF. I designed, built and run it on my own.

- **Format-preserving Word writer.** Edits the document line by line and checks the result before saving; if a change would move anything in the layout, it is refused.
- **Real payments.** Razorpay plans, UPI AutoPay subscriptions, webhooks, coupons and a referral system that ignores sign-ups from the same device.
- **Production on my own server.** FastAPI, PostgreSQL 16, Gotenberg and Caddy in Docker Compose on a VPS in India, the website on Cloudflare Pages, nightly encrypted backups.
- **Measured, not guessed.** Load-tested up to 300 simulated users with no server errors, and about doubled throughput (roughly 20 to 40 requests per second) on the same machine.
- **An owner's dashboard.** Health checks, live traffic, users, payments and security in one private admin panel.
- **More than 1,280 automated tests.**

**[Open the live app](https://www.cvisify.com/)** &nbsp;|&nbsp; [Project page](https://ravitejhegde.github.io/cvisify/) &nbsp;|&nbsp; [Code](https://github.com/Ravitejhegde/ResumeOptimizer_version_2)

## Other projects

| Project | What it does | Built with |
|---|---|---|
| **TrustScoreAI** | Tells AI-generated images from human-made ones using error level analysis, metadata and noise analysis, and gives a confidence score with a PDF report. | Python, TensorFlow, OpenCV, FastAPI, Streamlit |
| **Smart Refrigerator** | Counts milk packets in a fridge in real time with a YOLO model I trained on my own annotated images, and alerts when stock runs low. | Python, YOLO, OpenCV, IoT, Streamlit |
| **AI Voice Assistant** | Understands spoken commands, answers questions and runs tasks on the computer, and replies by voice. | Python, speech recognition, NLP, text-to-speech, OpenAI API |

## Experience

**AI & ML Intern, Edutainer PAT Technologies** &nbsp;|&nbsp; Bengaluru &nbsp;|&nbsp; Feb 2026 to Jun 2026<br>
Built computer vision applications for real-time object detection: collected and annotated image datasets, trained custom YOLO models,
measured and improved detection accuracy, and built the smart refrigerator system for automated inventory.

## Tools I work with

| Area | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **AI / ML** | ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **Running it** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |

## Education

- **Master of Computer Applications (MCA)**, KLE Institute of Technology, Hubballi &nbsp;|&nbsp; 2026 &nbsp;|&nbsp; CGPA 8.20
- **Bachelor of Computer Applications (BCA)**, PES Institute of Technology, Shivamogga &nbsp;|&nbsp; 2024 &nbsp;|&nbsp; CGPA 8.92

## Right now

Improving CVisify, and looking for a full-time role in software engineering, AI/ML or customer engineering,
remote or in Bengaluru. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/ravitej-hegde-b00562283/) or [e-mail](mailto:hegderaviteja21@gmail.com).
