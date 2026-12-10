<p align="center">
  <img src="./assets/archmage-banner.jpg" alt="ARCHMAGE — Where curiosity becomes mastery" width="100%" />
</p>

<h1 align="center">H. M. Ahsan Habib Kushal</h1>

<p align="center">
  <b>Applied AI · Software engineering · Medical vision-language research</b><br />
  Learning the theory. Engineering the solution.
</p>

<p align="center">
  <a href="https://ahsanhabibkushal.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0B3D2E?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=52E0A3" alt="Visit my portfolio" /></a>
  <a href="https://huggingface.co/Archmage64"><img src="https://img.shields.io/badge/Hugging%20Face-0B3D2E?style=for-the-badge&amp;logo=huggingface&amp;logoColor=E8CF88" alt="Models on Hugging Face" /></a>
  <a href="https://www.linkedin.com/in/h-m-ahsan-habib-kushal-0263731a1/"><img src="https://img.shields.io/badge/LinkedIn-0B3D2E?style=for-the-badge" alt="Connect on LinkedIn" /></a>
  <a href="mailto:kushalahsan@gmail.com"><img src="https://img.shields.io/badge/Email-0B3D2E?style=for-the-badge&amp;logo=gmail&amp;logoColor=52E0A3" alt="Email kushalahsan@gmail.com" /></a>
</p>

<p align="center">
  <b>Open to research, internships &amp; collaboration</b><br />
  <sub>Dhaka, Bangladesh · NITER, University of Dhaka</sub>
</p>

<p align="center">
  <a href="#selected-work">Selected work</a> &nbsp;·&nbsp;
  <a href="#research">Research</a> &nbsp;·&nbsp;
  <a href="#toolkit">Toolkit</a> &nbsp;·&nbsp;
  <a href="#education-and-achievements">Education</a> &nbsp;·&nbsp;
  <a href="#connect">Connect</a>
</p>

---

## About

I'm a final-year **Computer Science and Engineering undergraduate at the National Institute of Textile Engineering and Research (NITER), University of Dhaka**. I build practical AI applications and full-stack systems, with interests in **Bangla NLP, computer vision, recommendation systems and contrastive learning**.

My thesis work explores how medical images and language can learn useful shared representations. Alongside research, I enjoy backend engineering, relational data modelling, CPU-friendly inference, competitive programming and building tools people can use.

<p align="center">
  <b>3.76 / 4.00</b> CGPA &nbsp;·&nbsp; <b>2nd</b> in class &nbsp;·&nbsp; <b>4th place</b> BAIC 2025, Senior category
</p>

## Selected work

### HeadlineGuard BD

**Flagship · Bangla NLP · Deployed application**

Clickbait detection built for Bangla news headlines. The deployed model blends **SVM and fine-tuned BanglaBERT** scores, with routes for a headline alone or a headline plus the article opening. The broader project compares classical ML, recurrent networks and transformers.

| Official test split · headline-only route | Result |
| :--- | ---: |
| Test examples | 3,012 |
| Accuracy | **82.84%** |
| Clickbait-class F1 | **75.56%** |

Project-reported results from the [model card](https://huggingface.co/Archmage64/HeadlineguardBD). A separate evaluation on 400 reserved headlines is awaiting human annotations.

**Python · scikit-learn · PyTorch · Transformers · Streamlit**  
[Try the app ↗](https://headlineguardbd.streamlit.app/) &nbsp;·&nbsp; [Explore the model](https://huggingface.co/Archmage64/HeadlineguardBD) &nbsp;·&nbsp; [Source code](https://github.com/AhsanCS64/HeadlineGuard_BD)

<details>
<summary><b>More evaluation context</b></summary>

The headline-plus-article-opening route reports **82.95% accuracy** and **76.78% clickbait-class F1** across **3,009 examples with usable openings**. The two routes use different input sets, so their results are not a like-for-like comparison. The openings are article text from the dataset; performance on actual pre-click snippets needs separate evaluation.

The earlier project comparison reported **validation macro F1 on the same split**:

| Model | Validation macro F1 |
| :--- | ---: |
| BanglaBERT | 0.8032 |
| Linear SVM | 0.7786 |

These earlier validation scores use a different evaluation setup and metric from the official-test clickbait-class F1 above.

</details>

<br />

<table>
<tr>
<td width="50%" valign="top">
  <h3>DocChat</h3>
  <p><sub><b>DOCUMENT Q&amp;A · RETRIEVAL</b></sub></p>
  <p>Ask questions about documents and follow the answer back to its source passages. BM25 retrieval, Gemini drafting and a LangGraph verification loop connect answers with the excerpts used to check them.</p>
  <p><sub>Python · Streamlit · BM25 · LangGraph · Gemini</sub></p>
  <p><a href="https://github.com/AhsanCS64/docchat"><b>Explore the project ↗</b></a></p>
</td>
<td width="50%" valign="top">
  <h3>MindScope</h3>
  <p><sub><b>EXPLAINABLE ML · INTERACTIVE APP</b></sub></p>
  <p>Explore student survey data and the features behind a recorded-label prediction. A five-model XGBoost ensemble pairs its predictions with SHAP explanations.</p>
  <p><sub>XGBoost · SHAP · TypeScript · FastAPI</sub></p>
  <p><a href="https://mind-scope-tau.vercel.app/#overview"><b>Try the app ↗</b></a> · <a href="https://github.com/AhsanCS64/MindScope">Source</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3>Detective Rice!</h3>
  <p><sub><b>COMPUTER VISION · MODEL DEPLOYMENT</b></sub></p>
  <p>Identify Bangladeshi rice varieties from close-up images of individual uncooked grains, with top-three predictions and support for PyTorch and ONNX Runtime inference.</p>
  <p><sub>PyTorch · ONNX Runtime · Streamlit</sub></p>
  <p><a href="https://detective-rice.streamlit.app/"><b>Try the app ↗</b></a> · <a href="https://github.com/AhsanCS64/Detective-Rice">Source</a></p>
</td>
<td width="50%" valign="top">
  <h3>CTRx</h3>
  <p><sub><b>CENTRAL TENANCY RECORDS · BACKEND</b></sub></p>
  <p>A tenancy-record system for verifiable rental histories and greater transparency between tenants and landlords, backed by relational data modelling and database migrations.</p>
  <p><sub>FastAPI · PostgreSQL · SQLAlchemy · Alembic</sub></p>
  <p><a href="https://ctrx-chi.vercel.app/"><b>Try the app ↗</b></a> · <a href="https://github.com/AhsanCS64/CTRx">Source</a></p>
</td>
</tr>
</table>

<details>
<summary><b>More projects — recommenders, full-stack systems and utilities</b></summary>

| Project | What it explores | Links |
| :--- | :--- | :--- |
| **GameSense V2** | Game recommendations from one favourite title or several liked games. | [Demo](https://gamesense-v2.streamlit.app/) · [Code](https://github.com/AhsanCS64/GameSenseV2) |
| **Scarlet Dish** | Ingredient- and season-aware discovery across nearly 10,000 South Asian recipes, semantic similarity and rule-based adaptation to seven cuisines. | [Demo](https://scarlet-dish.streamlit.app/) · [Code](https://github.com/AhsanCS64/Scarlet-Dish) |
| **KhamarBari** | Farm management for livestock, poultry, fisheries, workforce, expenses, orders and production. React, Node.js, Express and MongoDB. | [Demo](https://khamar-bari-v2-rho.vercel.app/) · [Code](https://github.com/AhsanCS64/KhamarBari_v2) |
| **CMRx** | Central Medical Records: medical-record management and disease tracking with PHP and MySQL. | [Demo](https://cmrx.rf.gd/cmrx/Homepage.php) · [Code](https://github.com/AhsanCS64/cmrx) |
| **ImageHater** | Document scanning with corner detection, perspective correction, cleanup and multi-page PDF export. Python, OpenCV and PyInstaller. | [Code](https://github.com/AhsanCS64/ImageHater) |
| **Time Zone Meeting Planner** | An interactive desktop utility for finding overlapping working hours across time zones with Python's `zoneinfo`. | [Code](https://github.com/AhsanCS64/Time-Zone-Meeting-Planner) |
| **FACTIV** | Garment-factory management with role-based operational modules. PHP and MySQL. | — |
| **LYKORA** | A water-intelligence **concept** for the garment industry: ETP monitoring, analytics and anomaly detection. | — |

</details>

<p align="center"><a href="https://github.com/AhsanCS64?tab=repositories"><b>Browse all repositories ↗</b></a></p>

## Research

### Medical vision-language learning

My undergraduate thesis direction is to **implement, study and evaluate two to three medical vision-language methods**, with an emphasis on contrastive objectives, image–report alignment and reproducible evaluation.

| Study | Current progress |
| :--- | :--- |
| **[GLoRIA](https://github.com/AhsanCS64/GLoRia---Implementation--Contrastive-Learning-)** | Implemented global and local image–text alignment on Kaggle, including a global-only versus global-plus-local comparison on held-out IU X-Ray retrieval. The training budget is limited; published CheXpert benchmark reproduction remains pending. |
| **[MedCLIP](https://github.com/AhsanCS64/MedCLIP--Pipeline-Implementation)** | Implemented a downstream experimental study using the released checkpoint, projection-head fine-tuning, classification and image–report retrieval. Classification ranking improved in the reported experiment; the small clinical retrieval evaluation did not beat random ranking overall. This is a modified experimental study, not an exact paper reproduction. |
| **Next questions** | Study local region-to-word retrieval scoring, strengthen evaluation and extend comparisons to additional medical vision-language methods. |

<details>
<summary><b>Reading foundations and research direction</b></summary>

**Foundations read:** FaceNet, SimCLR, SimCSE, MoCo, BYOL, SimSiam and CLIP.  
**Implementation studies:** GLoRIA and MedCLIP.  
**Further reading targets:** BioViL, CheXzero, LoVT, CXR-CLIP and KAD.

References: [GLoRIA official implementation](https://github.com/marshuang80/gloria) · [MedCLIP official implementation](https://github.com/RyanWangZf/MedCLIP) · [Awesome CLIP in Medical Imaging](https://github.com/zhaozh10/Awesome-CLIP-in-Medical-Imaging).

My longer-term goal is to contribute rigorous research in contrastive learning, image processing and NLP while continuing to build useful AI applications.

</details>

## Toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python · Java · C++ · C · JavaScript · TypeScript · PHP · SQL |
| **AI and data** | PyTorch · scikit-learn · Transformers · XGBoost · SHAP · OpenCV · ONNX Runtime · Streamlit |
| **Retrieval and LLM applications** | BM25 · LangGraph · Gemini |
| **Web and backend** | FastAPI · React · Node.js · Express · SQLAlchemy · Alembic |
| **Databases and tools** | PostgreSQL · MySQL · MongoDB · Git · GitHub · Docker · Vercel · PyInstaller |

## Education and achievements

**B.Sc. in Computer Science and Engineering — undergraduate**  
National Institute of Textile Engineering and Research (NITER), University of Dhaka

| Academic record | Details |
| :--- | :--- |
| **CGPA** | **3.76 / 4.00** · 2nd in class |
| **Highest semester GPA** | **3.94 / 4.00** |
| **BAIC 2025** | **4th place** · Senior category |
| **Science community** | Organizing Secretary, NITER Science Society |
| **Computing community** | Deputy Treasurer, NITER Computer Club |

### Certifications

| Credential | Issuer | Year |
| :--- | :--- | :---: |
| Deep Learning Specialization | DeepLearning.AI · Andrew Ng | 2026 |
| Machine Learning Specialization | DeepLearning.AI · Andrew Ng | 2026 |
| PyTorch Professional Certificate | DeepLearning.AI | 2026 |
| IBM Data Science Professional Certificate | IBM | 2026 |

## GitHub activity

<p>
  <a href="https://github.com/AhsanCS64?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="https://github.com/AhsanCS64">Contributions</a> &nbsp;·&nbsp;
  <a href="https://github.com/AhsanCS64?tab=stars">Stars</a>
</p>

<details>
<summary><b>View statistics, languages, streak and contribution graph</b></summary>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AhsanCS64&amp;theme=github_dark&amp;title_color=52E0A3&amp;text_color=C9D1D9&amp;bg_color=0D1117&amp;border_color=0D1117&amp;icon_color=E8CF88&amp;chart_color=2EA56B" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AhsanCS64&amp;theme=github&amp;title_color=166534&amp;text_color=24292F&amp;bg_color=FFFFFF&amp;border_color=FFFFFF&amp;icon_color=166534&amp;chart_color=2EA56B" width="350" alt="GitHub activity statistics for AhsanCS64" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AhsanCS64&amp;theme=github_dark&amp;title_color=52E0A3&amp;text_color=C9D1D9&amp;bg_color=0D1117&amp;border_color=0D1117&amp;icon_color=E8CF88&amp;chart_color=2EA56B" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AhsanCS64&amp;theme=github&amp;title_color=166534&amp;text_color=24292F&amp;bg_color=FFFFFF&amp;border_color=FFFFFF&amp;icon_color=166534&amp;chart_color=2EA56B" width="350" alt="Public repositories grouped by primary language" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=AhsanCS64&amp;theme=dark&amp;hide_border=true&amp;background=0D1117&amp;ring=52E0A3&amp;fire=E8CF88&amp;currStreakLabel=52E0A3" />
    <img src="https://streak-stats.demolab.com?user=AhsanCS64&amp;hide_border=true&amp;background=FFFFFF&amp;ring=166534&amp;fire=166534&amp;currStreakLabel=166534" width="490" alt="GitHub contribution streak for AhsanCS64" />
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AhsanCS64&amp;theme=github_dark&amp;title_color=52E0A3&amp;text_color=C9D1D9&amp;bg_color=0D1117&amp;border_color=0D1117&amp;icon_color=E8CF88&amp;chart_color=2EA56B" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AhsanCS64&amp;theme=github&amp;title_color=166534&amp;text_color=24292F&amp;bg_color=FFFFFF&amp;border_color=FFFFFF&amp;icon_color=166534&amp;chart_color=2EA56B" width="100%" alt="GitHub profile summary and contribution graph" />
</picture>

<sub>Cards are generated by external services. The language chart groups repositories by their primary language.</sub>

</details>

## Connect

I'm happy to talk about **deep learning, Bangla NLP, medical vision-language learning, software engineering or competitive programming**. I'm open to research projects, internships and collaborations.

**[kushalahsan@gmail.com](mailto:kushalahsan@gmail.com)** &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/h-m-ahsan-habib-kushal-0263731a1/) &nbsp;·&nbsp; [Portfolio](https://ahsanhabibkushal.vercel.app/) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/Archmage64)

---

<p align="center">
  <b>Curiosity → Knowledge → Understanding → Mastery</b><br />
  <sub>Made with curiosity, code and a little magic.</sub>
</p>
