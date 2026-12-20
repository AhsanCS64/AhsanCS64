<p align="center">
  <img src="./assets/archmage-banner.jpg" width="100%" alt="Archmage — Where curiosity becomes mastery" />
</p>

<h1 align="center">H. M. Ahsan Habib Kushal</h1>

<p align="center">
  <strong>Applied AI · Software engineering · Medical vision-language research</strong><br>
  Dhaka, Bangladesh
</p>

<p align="center">
  <a href="https://ahsanhabibkushal.vercel.app/"><strong>Portfolio</strong></a> ·
  <a href="https://huggingface.co/Archmage64">Hugging Face</a> ·
  <a href="https://www.linkedin.com/in/ahsanhabibkushal/">LinkedIn</a> ·
  <a href="mailto:kushalahsan@gmail.com">Email</a>
</p>

I'm a final-year Computer Science and Engineering student at **NITER, University of Dhaka**. I work on Bangla news classification, disaster response simulations and full-stack web applications. My thesis explores how models connect chest X-rays with radiology reports.

I'm open to **research collaborations, internships and software projects**.

[Projects](#selected-projects) · [Research](#research) · [Toolkit](#toolkit) · [Credentials](#credentials)

## Selected projects

### Crisis Room of Control

How many people can relief teams reach in the first 24 hours of a flood? I built a simulator where you can change the fleet, move incidents and replay the same scenario with different dispatch policies.

[**Try the simulation**](https://crisis-room-of-control.streamlit.app/) · [Source code](https://github.com/AhsanCS64/Crisis-Room-of-Control)

[![Crisis Room of Control showing a simulated river flood across Bangladesh, with team locations, queued incidents and response coverage](./assets/crc-national-response.jpeg)](https://crisis-room-of-control.streamlit.app/)

- **Dispatch** · Route emergency vehicles through Dhanmondi or coordinate rescue, medical and relief teams across Bangladesh's 64 districts.
- **Reinforcement learning** · Compare a trained MaskablePPO agent with rule-based dispatch and inspect the actions available at each decision.
- **Computer vision** · Assess damage in paired satellite images with DINOv2 and MobileNetV3. An optional CLIP model matches clothing descriptions to people in a synthetic gallery.

### HeadlineGuard BD

I combined a linear SVM with fine-tuned BanglaBERT to detect clickbait in Bangla news. On **3,012 headlines** from the official test split, the headline-only model achieved **82.84% accuracy** and **75.56% clickbait-class F1**.

[**Try a headline**](https://headlineguardbd.streamlit.app/) · [Model and results](https://huggingface.co/Archmage64/HeadlineguardBD) · [Source code](https://github.com/AhsanCS64/HeadlineGuard_BD)

<details>
<summary>What changes when the article opening is available?</summary>

The model that also reads the article opening scored 82.95% accuracy and 76.78% clickbait-class F1 on 3,009 examples with usable openings. The different sample counts limit direct comparison. The openings came from the dataset. Evaluating the snippets readers actually see before clicking is a separate task.

Earlier validation runs measured macro F1 across both classes. BanglaBERT scored 0.8032 and the linear SVM scored 0.7786. A separate set of 400 reserved headlines awaits human annotation.

</details>

### More projects

- **[AgentAgro](https://github.com/AhsanCS64/Agent-Agro)** maps farmland in satellite images and flags changes between dates. [Model weights](https://huggingface.co/Archmage64/AgentAgro)
- **[সংবিধান বিশেষজ্ঞ](https://github.com/AhsanCS64/ReCoDE-Legal-Intelligence)** searches constitutional sources in Bangla and English and lets learners practise preparing a fictional case. [Model files](https://huggingface.co/Archmage64/ReCoDE-Legal-Intelligence)
- **[Paperdesk](https://github.com/AhsanCS64/Paperdesk)** searches across PDFs and links answers to the quoted pages. [Demo](https://paperdesk-v16.streamlit.app/)
- **[CTRx](https://github.com/AhsanCS64/CTRx)** gives tenants and landlords a shared record of verified tenancy and rent payments. [Demo](https://ctrx-chi.vercel.app/)

<details>
<summary><strong>Explore more AI applications, web platforms and utilities</strong></summary>

#### AI and machine learning

- [DocChat](https://github.com/AhsanCS64/docchat) checks generated answers against passages retrieved with BM25 using a LangGraph workflow. [Demo](https://docchat-kushal.streamlit.app/)
- [Detective Rice!](https://github.com/AhsanCS64/Detective-Rice) ranks three possible Bangladeshi rice varieties from a photo of one grain. [Demo](https://detective-rice.streamlit.app/)
- [MindScope](https://github.com/AhsanCS64/MindScope) uses SHAP to explain how five XGBoost models predict recorded labels in student survey data. [Demo](https://mind-scope-tau.vercel.app/)
- [Math Mage](https://github.com/AhsanCS64/mathmage) shows each tool call and calculation behind a conversational answer. [Demo](https://mathmage.streamlit.app/)
- [GameSense V2](https://github.com/AhsanCS64/GameSenseV2) recommends games based on one or more favourites. [Demo](https://gamesense-v2.streamlit.app/)
- [Scarlet Dish](https://github.com/AhsanCS64/Scarlet-Dish) searches nearly 10,000 South Asian recipes by ingredients and season. [Demo](https://scarlet-dish.streamlit.app/)

#### Software and utilities

- [KhamarBari](https://github.com/AhsanCS64/KhamarBari_v2) tracks farm production, workers, orders and expenses across branches. [Demo](https://khamar-bari-v2-rho.vercel.app/)
- [CMRx](https://github.com/AhsanCS64/cmrx) manages medical records and tracks diagnoses over time. [Demo](https://cmrx.rf.gd/cmrx/Homepage.php)
- [ImageHater](https://github.com/AhsanCS64/ImageHater) detects document edges, corrects perspective and exports multi-page PDFs.
- [Time Zone Meeting Planner](https://github.com/AhsanCS64/Time-Zone-Meeting-Planner) finds overlapping work hours across time zones.
- **FACTIV** manages garment factory operations with role-based access.
- **LYKORA** is a concept for monitoring water treatment and detecting anomalies in garment factories.

[Browse all repositories](https://github.com/AhsanCS64?tab=repositories)

</details>

## Research

**Can a model locate the part of a chest X-ray described in a radiology report?**

I implemented and ran **seven medical vision-language experiments** on Kaggle under the supervision of **Shakila Shafiq** at NITER. I used the authors' GitHub repositories as starting points and adapted the experiments to the datasets and computing resources I had available.

### LoVT transfer pilot

I adapted a ResNet-50 with LoVT for one epoch on **2,637 Indiana University chest X-rays and their reports**. I then trained classifiers on frozen features from the original ImageNet encoder and the adapted encoder. I evaluated both on the same 2,500 ChestMNIST-64 test images.

![ChestMNIST-64 pilot comparing ImageNet and LoVT. AUROC increased for all five findings, with the largest gain for cardiomegaly, from 0.592 to 0.692.](./assets/lovt-transfer.png)

Across five findings, **macro AUROC rose from 0.643 to 0.689** in this single-seed pilot. Retrieval was harder. On 369 held-out image–report pairs, the matching report ranked first for just 0.81% of images.

To measure how much sentence-to-region matching contributed, I'd repeat training with the same data and budget using only whole images and reports.

[My results](https://github.com/AhsanCS64/Ahsan_Portfolio/blob/master/Frontend/src/data/research.js) · [LoVT paper](https://arxiv.org/abs/2112.02889) · [Authors' code](https://github.com/philip-mueller/lovt/tree/f548985d0e56989107948df983a7d508fe510878)

### Image–report retrieval and classification

- **GLoRIA** · I trained with and without word–region alignment. Across three seeds and 351 held-out IU X-Ray pairs, adding local alignment raised image-to-report Recall@10 from 7.03% to 7.31%. [My implementation](https://github.com/AhsanCS64/GLoRia---Implementation--Contrastive-Learning-) · [Authors' code](https://github.com/marshuang80/gloria)
- **MedCLIP** · I froze the encoders and tuned the projection heads and temperature. Macro AUROC rose from 0.3535 to 0.8081 on a held-out ChestMNIST subset. Exact-match accuracy stayed below an always-negative baseline, and retrieval failed to beat random ranking overall. [My implementation](https://github.com/AhsanCS64/MedCLIP--Pipeline-Implementation) · [Authors' code](https://github.com/RyanWangZf/MedCLIP)

### Phrase localisation and zero-shot prediction

- **BioViL** · I mapped a phrase to a region on one Open-i X-ray. Mean intersection over union with the reference box was 0.455 across five thresholds. [Authors' code](https://github.com/microsoft/hi-ml/tree/b67c1d27c6b17d8e8ff01f8c507f3cabdb307388/hi-ml-multimodal)
- **CheXzero** · On 12 selected Open-i images, rewording a pneumonia prompt moved one positive case below the 0.5 threshold. Every positive still ranked above every negative. [Authors' code](https://github.com/rajpurkarlab/CheXzero)
- **CXR-CLIP** · I evaluated a pretrained ResNet-50 on 2,500 ChestMNIST images. Preliminary AUROC ranged from 0.655 for atelectasis to 0.826 for pleural effusion. [Authors' code](https://github.com/Soombit-ai/cxr-clip)
- **KAD** · I ran KAD-224 on 2,500 ChestMNIST images across five findings. The checkpoint configuration references ChestX-ray14, the source of ChestMNIST, so possible training data overlap is still an open question. [Authors' code](https://github.com/xiaoman-zhang/KAD)

The CXR-CLIP and KAD notebooks ran interactively. I still need to verify both results in fresh sessions.

## Toolkit

- **Languages** · Python, SQL, TypeScript, JavaScript, C++, C, Java, PHP
- **Machine learning** · PyTorch, Transformers, scikit-learn, XGBoost, SHAP, OpenCV, ONNX Runtime
- **Retrieval and applications** · FAISS, BM25, LangGraph, Gemini, Streamlit
- **Web and data** · FastAPI, React, Node.js, Express, SQLAlchemy, Alembic, PostgreSQL, MySQL, MongoDB
- **Development** · Git, Docker, Vercel, PyInstaller

## Credentials

**B.Sc. in Computer Science and Engineering, in progress**<br>
National Institute of Textile Engineering and Research, University of Dhaka

- **2nd in my department** with a CGPA of **3.76/4.00** after six semesters. My highest semester GPA was 3.94/4.00.
- **4th place** in the senior category at BAIC 2025 and **5th place** at the NITER Innovate Hackathon.
- Organizing Secretary at NITER Science Society and Deputy Treasurer at NITER Computer Club.

<details>
<summary><strong>Professional certificates and specializations</strong></summary>

- [IBM AI Engineering Professional Certificate](https://www.credly.com/badges/34d55b30-25b8-4827-8512-227e45d27223)
- [IBM Data Science Professional Certificate](https://www.coursera.org/account/accomplishments/professional-cert/WONVSK7AXK14)
- [Deep Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/0XXI95BCSCB6)
- [Machine Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/BMUJJZF86X8W)
- [PyTorch for Deep Learning](https://www.coursera.org/account/accomplishments/professional-cert/AKKNOEB1ZK53)

</details>

---

<p align="center">
  <strong>Get in touch</strong><br>
  <a href="mailto:kushalahsan@gmail.com">kushalahsan@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/ahsanhabibkushal/">LinkedIn</a> ·
  <a href="https://www.researchgate.net/profile/H-M-Kushal">ResearchGate</a>
</p>
