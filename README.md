📊 YouTube Trending Analysis

This project explores the YouTube Trending Videos Dataset using Python and popular data analysis libraries.
The goal is to understand patterns in trending videos — which categories dominate, how engagement (likes, comments) varies, and what factors may influence a video’s trending status.

🔹 Project Overview

Dataset: YouTube Trending Video Dataset (Kaggle)

Country Analyzed: United States (USvideos.csv)

Approach: Exploratory Data Analysis (EDA) + Visualizations

Tools: Python, Pandas, Matplotlib, Seaborn, WordCloud

🔹 Key Questions Explored

Which categories dominate YouTube trending videos?

Do likes, dislikes, and comments have any relationship with views?

How quickly does a video become trending after upload?

Which channels appear most frequently in trending?

What are the common words in trending video titles?

🔹 Tech Stack

Python 🐍

Jupyter Notebook

Libraries: Pandas, NumPy, Matplotlib, Seaborn, WordCloud

🔹 How to Run

Clone this repo or download ZIP

git clone https://github.com/<your-username>/YouTube-Trending-Analysis.git
cd YouTube-Trending-Analysis


Install dependencies

pip install -r requirements.txt


Download USvideos.csv from Kaggle and place it inside data/ folder.

Open notebook

jupyter notebook notebooks/youtube_trending_analysis.ipynb

🔹 Sample Insights

Entertainment and Music categories dominate trending videos.

High view videos don’t always mean high likes/dislikes ratio.

Trending delay (upload → trending) differs across categories.

Some channels consistently appear in trending (strong fan base).

WordCloud shows click-bait style keywords are common in trending titles.

📷 Example Visualizations

(You can add images later from your notebook charts)

Category distribution (Bar Chart)

Correlation heatmap (Views, Likes, Comments)

WordCloud of trending video titles

🔹 Folder Structure
YouTube-Trending-Analysis/
│── data/
│   └── sample_USvideos.csv
│── notebooks/
│   └── youtube_trending_analysis.ipynb
│── requirements.txt
│── README.md
│── LICENSE

🔹 License

This project is licensed under the MIT License — free to use and modify.

✍️ Author: Anmol Thakur
📌 Aspiring Data Analyst / Data Scientist
