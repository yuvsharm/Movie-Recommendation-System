# Movie Recommendation System

A content-based movie recommendation application built using Python, Machine Learning, NLP techniques, and Streamlit.

## Project Overview

The Movie Recommendation System suggests movies similar to a user's selected movie based on movie metadata and content similarity.

It uses the TMDB 5000 dataset to analyse movie information and identify similar movies through a content-based filtering approach.

## Features

- Search and select movies from the available dataset.
- Recommend similar movies based on content similarity.
- Process movie metadata such as genres, keywords, cast, and overview.
- Interactive web interface built with Streamlit.
- Display multiple movie recommendations.

## Technology Stack

- **Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **NLP:** Text Preprocessing, CountVectorizer
- **Similarity Algorithm:** Cosine Similarity
- **Frontend:** Streamlit
- **Dataset:** TMDB 5000 Movie Dataset

## Recommendation Workflow

1. Load and explore the TMDB movie dataset.
2. Clean and preprocess movie metadata.
3. Extract relevant features such as genres, keywords, cast, and overview.
4. Combine selected metadata into feature representations.
5. Apply CountVectorizer to convert text into numerical vectors.
6. Calculate cosine similarity between movies.
7. Return the top 5 similar movie recommendations.

## Project Structure

```text
Movie-Recommendation-System/
│
├── data/
│   ├── netflix/
│   ├── tmdb_5000_credits.csv
│   └── tmdb_5000_movies.csv
│
├── image.png
├── streamlit_app.py
├── requirements.txt
├── README.md
├── LICENSE
└── Todo.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/yuvsharm/Movie-Recommendation-System.git
cd Movie-Recommendation-System
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run streamlit_app.py
```

Open the local URL displayed in the terminal.

## Application Preview

Add your own application screenshot here after capturing it.

## Future Enhancements

- Improve movie search and filtering.
- Display movie posters, ratings, and descriptions.
- Enhance recommendation quality.
- Add more interactive features.


## Author

**Yuvraj Sharma**

- GitHub: [@yuvsharm](https://github.com/yuvsharm)
- Project: [Movie Recommendation System](https://github.com/yuvsharm/Movie-Recommendation-System)

## Original Project Attribution

This project is based on the original work by Zentise. Original source code and applicable license terms are acknowledged. Please refer to the original repository for attribution and licensing details.

## License

Refer to the included LICENSE file for licensing information.