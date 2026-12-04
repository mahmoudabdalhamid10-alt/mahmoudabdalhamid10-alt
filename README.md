<img src="https://github.com/user-attachments/assets/a0b89349-faa1-4f2f-a27d-cd79d54a7d84" width="100%" />

**AI & Data Science student, Egypt.** I build machine learning that ships, and I publish the weak numbers next to the good ones.

<p align="left">
  <a href="https://www.linkedin.com/in/mahmoud-abdel-hamid-513363406/"><img src="https://img.shields.io/badge/LinkedIn-1c1410?style=for-the-badge&logo=linkedin&logoColor=fb923c" alt="LinkedIn" /></a>
  <a href="mailto:mahmoudabdalhamid10@gmail.com"><img src="https://img.shields.io/badge/Email-1c1410?style=for-the-badge&logo=gmail&logoColor=fb923c" alt="Email" /></a>
  <a href="https://github.com/mahmoudabdalhamid10-alt"><img src="https://img.shields.io/badge/GitHub-1c1410?style=for-the-badge&logo=github&logoColor=fb923c" alt="GitHub" /></a>
</p>

## About

```bash
mahmoud@github:~$ cat about.txt

name         : "Mahmoud Abdel Hamid"
role         : "AI & Data Science student"
country      : "Egypt"
focus        : "Machine learning, Arabic NLP, recommender systems"
shipped      : "Sindbad, Plant Doctor, Masreyyat, Egypt Open Data API"
open-source  : "category_encoders #574 (merged), tslearn #840 (open)"
stack        : "Python, scikit-learn, FastAPI, Postgres, JavaScript"
habit        : "Publish the weak numbers next to the good ones."

mission:
  Turn raw data into working ML products, with results I can defend.

mahmoud@github:~$ ls projects/
sindbad/  plant-doctor/  masreyyat/  egypt-open-data-api/  telco-churn-pipeline/  timeseries-benchmark/

mahmoud@github:~$ _
```

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<b>Sindbad</b> &nbsp;<sub>·&nbsp;<a href="https://sindbad.onrender.com">live</a></sub><br/>
<sub>Arabic/English B2B marketplace on FastAPI and Postgres, admin dashboard, hybrid recommender: TF-IDF, item-item CF, SVD, popularity fallback for new users.</sub><br/>
<code>HitRate@10 0.758</code> <sub>vs 0.205 for popularity, on synthetic buyers</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/mahmoudabdalhamid10-alt/plant-doctor">Plant Doctor</a></b> &nbsp;<sub>·&nbsp;<a href="https://mahmoudabdalhamid10-alt.github.io/plant-doctor/">live</a></sub><br/>
<sub>Leaf photo to disease and treatment advice in Arabic. The model runs in the browser (ONNX), so photos never leave the device.</sub><br/>
<code>97.9%</code> <sub>PlantVillage test split, and 15.7% on real field photos</sub>
</td>
</tr>
<tr>
<td valign="top">
<b>Masreyyat</b><br/>
<sub>Egyptian Arabic sentiment baseline: character n-gram TF-IDF and logistic regression, stress-tested on Egyptian-dialect tweets.</sub><br/>
<code>94.4%</code> <sub>in-domain, 54.0% on Egyptian tweets. The gap is the point.</sub>
</td>
<td valign="top">
<b>Egypt Open Data API</b> &nbsp;<sub>·&nbsp;<a href="https://egypt-open-data-api.onrender.com/">live</a></sub><br/>
<sub>JSON API for official fuel prices, EGP reference rates and World Bank series. Every response names its source and licence.</sub><br/>
<code>FastAPI</code> <sub>OpenAPI docs at /docs, live on Render</sub>
</td>
</tr>
<tr>
<td valign="top">
<b>telco-churn-pipeline</b><br/>
<sub>Churn prediction on IBM Telco data: leakage-safe sklearn pipeline, calibrated probabilities, cost-based threshold, test set used once.</sub><br/>
<code>ROC-AUC 0.849</code> <sub>held-out test set</sub>
</td>
<td valign="top">
<b>timeseries-benchmark</b><br/>
<sub>Time-series classification and clustering on five UCR datasets: Euclidean vs DTW 1-NN vs a ROCKET-style classifier written from scratch.</sub><br/>
<code>reproducible</code> <sub>tests and raw result tables in the repo</sub>
</td>
</tr>
</table>

## Open source

- **<a href="https://github.com/scikit-learn-contrib/category_encoders/pull/574">category_encoders #574</a>** (merged): fixed `RankHotEncoder` failing on empty (zero-row) input. Closes #573.
- **<a href="https://github.com/tslearn-team/tslearn/pull/840">tslearn #840</a>** (open): adds a Sakoe-Chiba band, measured from the match start, to subsequence DTW (#337). Tested against a brute-force reference.
- **<a href="https://github.com/tslearn-team/tslearn/pull/835">tslearn #835</a>** (closed): feature-size checks in the cross-distance functions. The maintainer merged an equivalent change in #838 and wrote that it reuses most of this work.

## Stack

<p align="left">
<img src="https://img.shields.io/badge/Python-1c1410?style=for-the-badge&logo=python&logoColor=fb923c" alt="Python" /> <img src="https://img.shields.io/badge/pandas-1c1410?style=for-the-badge&logo=pandas&logoColor=fb923c" alt="pandas" /> <img src="https://img.shields.io/badge/NumPy-1c1410?style=for-the-badge&logo=numpy&logoColor=fb923c" alt="NumPy" /> <img src="https://img.shields.io/badge/scikit--learn-1c1410?style=for-the-badge&logo=scikitlearn&logoColor=fb923c" alt="scikit-learn" />
<br/>
<img src="https://img.shields.io/badge/FastAPI-1c1410?style=for-the-badge&logo=fastapi&logoColor=fb923c" alt="FastAPI" /> <img src="https://img.shields.io/badge/SQLite-1c1410?style=for-the-badge&logo=sqlite&logoColor=fb923c" alt="SQLite" /> <img src="https://img.shields.io/badge/Streamlit-1c1410?style=for-the-badge&logo=streamlit&logoColor=fb923c" alt="Streamlit" /> <img src="https://img.shields.io/badge/JavaScript-1c1410?style=for-the-badge&logo=javascript&logoColor=fb923c" alt="JavaScript" />
</p>

## Numbers

<p align="center">
<img src="https://github-stats-extended.vercel.app/api?username=mahmoudabdalhamid10-alt&show_icons=true&hide_rank=true&hide_border=true&bg_color=0d1117&title_color=67e8f9&icon_color=a78bfa&text_color=dbeafe&border_radius=14&disable_animations=true&hide=stars%2Cprs%2Cissues%2Ccontribs&custom_title=Code+in+motion" alt="Public commit activity" />
<img src="https://github-stats-extended.vercel.app/api/top-langs?username=mahmoudabdalhamid10-alt&layout=compact&hide_border=true&bg_color=0d1117&title_color=67e8f9&text_color=dbeafe&langs_count=6&border_radius=14&disable_animations=true" alt="Languages by public repository code size, not proficiency" />
</p>

<p align="center"><sub>Language mix reflects public repository code size, not proficiency.</sub></p>

<p align="center"><img src="https://komarev.com/ghpvc/?username=mahmoudabdalhamid10-alt&amp;style=for-the-badge&amp;color=0b1220&amp;label=PROFILE+VIEWS" alt="Profile views" /></p>
