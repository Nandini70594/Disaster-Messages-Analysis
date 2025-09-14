📊 Disaster Messages Analysis

This project analyzes disaster response messages and visualizes key insights using Python, Pandas, Matplotlib, and Seaborn.
It helps in understanding data distribution, message sources, and common themes in disaster-related communications.

📁 Dataset
Dataset used: Disaster Response Messages (https://www.kaggle.com/datasets/sidharth178/disaster-response-messages)

Columns:
id → Unique identifier for each message
message → Disaster message text
original → Message in original language (may have missing values)
genre → Source of message (direct, social, or news)

🎯 Objective

This project aims to:
Explore data structure and missing values
Visualize distribution of message sources (genre)
Identify the most common words (after removing stopwords)
Analyze the distribution of message lengths

📊 Visualizations

Plots are generated and saved in the figures/ folder:
Missing Values Heatmap – Highlights columns with missing data
Genre Distribution Bar Plot – Compares message counts across direct, news, and social
Top 10 Most Frequent Words (Stopwords Removed) – Shows meaningful words used in disaster messages
Message Length Histogram – Visualizes the distribution of message lengths
Message Length by Genre (Boxplot) – Compares message lengths across different genres

Example output:


🛠️ Requirements

Install dependencies: pip install pandas seaborn matplotlib nltk
Note: In the notebook, nltk.stopwords will be downloaded automatically when you run the relevant cell

▶️ How to Run

Open Jupyter Notebook in the folder containing analysis.ipynb
Run all cells sequentially
Plots will be displayed in the notebook and saved in the figures/ folder

Project Structure:

├── analysis.ipynb         
├── figures                
│   ├── missing_values.png
│   ├── genre_counts.png
│   ├── top_words_cleaned.png
│   ├── message_length_distribution.png
│   └── message_length_by_genre.png
└── README.md               


🔎 Observations

Most messages come from the direct genre, followed by news
Average message length is around 60–80 characters
Common words include disaster-related terms like water, food, flood, please