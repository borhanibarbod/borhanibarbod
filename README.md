# Barbod Borhani

I’m a final-year AI Engineering student at Bahçeşehir University in Istanbul, interested in applied machine learning and efficient AI systems. I build and evaluate tools for speech recognition, image restoration, sensor analysis and AI-assisted software development. I’m especially interested in how well these systems work on everyday hardware.

🟢 **Open to AI engineering and machine learning roles** · [Portfolio](https://borhanibarbod.github.io/) · [LinkedIn](https://www.linkedin.com/in/barbod-borhani-07a1422a5/) · [Email](mailto:borhanibarbod@gmail.com)

## Selected projects

### [Voice Action Desktop](https://github.com/Vantage-AILabs/Voice-Action-Desktop)

Our team built a Windows application for finding files and launching programs by voice. I prepared the audio data, [fine-tuned Whisper](https://github.com/Vantage-AILabs/Voice-Action-Desktop/commit/b7eb071c5f515214d6370e46dac7b552bc60d787), and worked on the [desktop app and installer](https://github.com/Vantage-AILabs/Voice-Action-Desktop/commit/fdb553146ad52f6076397752096d66ecdb21b777).

I compared [the original and fine-tuned Whisper models](https://github.com/borhanibarbod/whisper-command-asr) on commands and conversational speech. Word error rate fell from **17.67% to 10.39%** on SLURP and rose from **23.46% to 25.45%** on EdAcc.

### [FastTranscriber](https://github.com/borhanibarbod/FastTranscriber)

I built a Windows desktop app to turn recorded classes into text for study notes. It runs Whisper locally with CPU and NVIDIA CUDA support and exports transcripts and subtitles. One test processed approximately 24 minutes of audio in **23.39 seconds (61.66× real time)**.

[Latest Windows release](https://github.com/borhanibarbod/FastTranscriber/releases/latest) · [User guide](https://github.com/borhanibarbod/FastTranscriber/blob/main/docs/USER_GUIDE.md)

### [NAFNet-Alpha](https://github.com/borhanibarbod/NAFNet-Alpha)

I adapted NAFNet so photographers can choose how much grain to keep in a photo. At the strongest setting, the model reached **42.60 dB PSNR** on 800 patches from my internal SIDD validation set.

[Compare sample photos](https://github.com/borhanibarbod/NAFNet-Alpha#results) · [Download the model](https://github.com/borhanibarbod/NAFNet-Alpha/releases/tag/v1.0)

### [MotionSense](https://github.com/borhanibarbod/motionsense)

I built a human activity recognition system with SVM, PCA, ONNX inference, FastAPI and an interactive sensor analysis workbench. The polynomial SVM achieved **96.37% accuracy** on the official UCI HAR test partition. Both ONNX exports matched all 10,299 recorded scikit-learn predictions. The official test partition had been explored in prior coursework; see the [evaluation protocol](https://github.com/borhanibarbod/motionsense/blob/main/docs/PROTOCOL.md) for the methodology.

### [Premium Interface Engineering](https://github.com/borhanibarbod/premium-interface-engineering)

I developed an open-source AI agent skill for evidence-based design decisions, frontend engineering, motion design and interface auditing. It includes a structured decision protocol, reference catalog and three Python utilities. All eight unit tests passed on Python 3.10 and 3.13 in GitHub Actions.

[Release v1.0.0](https://github.com/borhanibarbod/premium-interface-engineering/releases/tag/v1.0.0)

### Bookstore on Kubernetes

I built a containerized Flask REST API with MongoDB and extended it with a React interface, Prometheus, Grafana and Kubernetes autoscaling. The advanced version completed **139,437 successful HTTP requests with zero errors** across four stages of a local synthetic load test.

[Core API](https://github.com/borhanibarbod/bookstore-kubernetes) · [Advanced application](https://github.com/borhanibarbod/bookstore-kubernetes-advanced)

## Current research

My capstone explores when a language model needs to look up documents before answering. I’m working on a router that makes that decision for each question to reduce response time and cost.

## Tools I’ve used

<img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Python-Dark.svg" width="36" height="36" alt="Python"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/PyTorch-Dark.svg" width="36" height="36" alt="PyTorch"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/TensorFlow-Dark.svg" width="36" height="36" alt="TensorFlow"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/ScikitLearn-Dark.svg" width="36" height="36" alt="scikit-learn"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/OpenCV-Dark.svg" width="36" height="36" alt="OpenCV"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/CPP.svg" width="36" height="36" alt="C++"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Docker.svg" width="36" height="36" alt="Docker"> <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Git.svg" width="36" height="36" alt="Git">

| Area | Languages and tools |
| --- | --- |
| Programming | Python, C++, Java, SQL |
| Machine learning | PyTorch, TensorFlow, scikit-learn, Hugging Face |
| Data and vision | pandas, NumPy, OpenCV |
| APIs and applications | FastAPI, Flask, React, MongoDB |
| Cloud and containers | Docker, Kubernetes, AWS, Azure, Google Cloud |
| Inference and monitoring | ONNX Runtime, Prometheus, Grafana |
| Development | Git, VS Code, Jupyter, Google Colab |

## Certifications

<a href="https://www.credly.com/badges/83e02287-370f-47b3-9337-d34ba0651f8c"><img src="assets/credentials/deep-learning.png" width="80" alt="IBM Deep Learning Professional Certificate"></a> <a href="https://www.credly.com/badges/6c8bfe3f-e0ee-4147-98cc-24dc3f0afc94"><img src="assets/credentials/ml-capstone.png" width="80" alt="Machine Learning Capstone"></a> <a href="https://www.credly.com/badges/ba1be2f1-00c3-4766-903d-ca697450bdb7"><img src="assets/credentials/advanced-deep-learning.png" width="80" alt="Advanced Deep Learning Specialist"></a> <a href="https://www.credly.com/badges/f17c2d97-05b4-4702-b6a8-64eadf5c54f5"><img src="assets/credentials/pytorch.png" width="80" alt="Deep Learning with PyTorch"></a>

| Credential | Institution | Completed |
| --- | --- | --- |
| [Deep Learning with PyTorch, Keras and TensorFlow Professional Certificate](https://www.coursera.org/account/accomplishments/specialization/OEOVMBYLDGXW) | IBM | May 2026 |
| [Machine Learning Professional Certificate](https://www.coursera.org/account/accomplishments/specialization/NOHV4WUKQJ99) | IBM | Dec 2025 |
| [Explainable AI (XAI) Specialization](https://www.coursera.org/account/accomplishments/specialization/VWO9F1GECNIW) | Duke University | Dec 2025 |

<details>
<summary>Additional coursework and certificates (7)</summary>

- [Migrating a Monolithic Website to Microservices on Google Kubernetes Engine](https://www.coursera.org/account/accomplishments/verify/RGFFSNCPVORN) · Google Cloud
- [Inferential Statistics](https://www.coursera.org/account/accomplishments/verify/MFYJI9IZ9BKB) · Duke University
- [Microservice Architectures](https://www.coursera.org/account/accomplishments/verify/F07T4DILGCYQ) · Vanderbilt University
- [Building HTTP APIs with Spring](https://www.coursera.org/account/accomplishments/verify/02U8HWGQ0KR9) · Vanderbilt University
- [Introduction to Microsoft Azure Cloud Services](https://www.coursera.org/account/accomplishments/verify/FATWCMADI08A) · Microsoft
- [Build Intelligent AI Agents with GenAI](https://www.coursera.org/account/accomplishments/verify/U71Y3661LGHO) · Starweaver
- [Functional Programming with Java and Threads](https://www.coursera.org/account/accomplishments/verify/GD4LYRF8NKOD) · Vanderbilt University

</details>

[View all badges on Credly](https://www.credly.com/users/barbod-borhani)
