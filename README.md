# Book Recommender System

## Project Overview

This repository implements a Book Recommender System in Python and exposes it through a lightweight Flask web app. The project demonstrates two recommendation strategies (popularity-based and item-based collaborative filtering), data pre-processing, model construction in a Jupyter notebook, and serialization of artifacts for fast serving.

## What we built

- A popularity-based recommender that lists high-confidence, well-rated books.
- An item-based collaborative filtering recommender that returns similar books for a given title using item-item cosine similarity.
- A Flask web application that loads precomputed artifacts and serves a simple UI to view popular books and request recommendations.

## Key files

- [book-recommender-system.ipynb](book-recommender-system.ipynb) — data exploration, model-building, and artifact generation.
- [app.py](app.py) — Flask application that loads pickles and serves routes/templates.
- `popular.pkl`, `pt.pkl`, `books.pkl`, `similarity_scores.pkl` — serialized artifacts used at runtime.
- `templates/` — HTML templates (`index.html`, `recommend.html`).
- `requirements.txt` — project dependencies.
- `Procfile` — deployment entry for platforms like Heroku.

## Data sources

- `Books.csv`, `Users.csv`, `Ratings.csv` — raw datasets used in the notebook to build recommenders.

## Methods & Implementation Details

1. Data preparation
	- Loaded raw CSVs and merged book metadata into the ratings table: `ratings_with_name = ratings.merge(books, on='ISBN')`.
	- Performed basic cleaning: duplicate checks and null counts.

2. Popularity-based recommender (non-personalized)
	- Aggregated number of ratings and average rating per `Book-Title`.
	- Applied a confidence filter (example threshold in the notebook: `num_ratings >= 250`) to select well-rated books.
	- Sorted by average rating and saved the top results as `popular.pkl`.

3. Item-based collaborative filtering
	- User & item filtering to reduce sparsity:
	  - Kept active users (users with >200 ratings) and frequently-rated books (>=50 ratings).
	- Constructed a pivot matrix: `pt = final_ratings.pivot_table(index='Book-Title', columns='User-ID', values='Book-Rating')` and filled missing values with zeros.
	- Computed item-item similarity using cosine similarity from scikit-learn: `similarity_scores = cosine_similarity(pt)`.
	- Implemented `recommend(book_name)` to fetch the book index, sort similarity scores, and return top-N similar books (title, author, image).
	- Serialized `pt`, `books`, and `similarity_scores` as pickles for the app.

4. Serving & deployment
	- A small Flask app (`app.py`) loads the pickles and serves two main pages: a popular-books view and a recommend view where users can choose a title and get similar books.
	- `Procfile` present for easy deployment to PaaS providers.

## How to run locally

1. Create and activate a Python virtual environment; install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Start the app (option A: Flask runner):

```powershell
$env:FLASK_APP = "app.py"
flask run
```

Option B: run directly:

```powershell
python app.py
```

3. Open `http://127.0.0.1:5000` in a browser.

## Important notes & rationale (useful for resumes/interviews)

- Preprocessing decisions (thresholding active users and frequently-rated books) reduce sparsity and improve signal quality for similarity computations.
- Item-based collaborative filtering using cosine similarity is interpretable and effective for catalogs of this size; precomputing similarities and pickling them shows production-aware design for low-latency serving.
- Limitations: cold-start for new books/users; scalability concerns because computing/storing a dense item-item similarity matrix is O(n^2). Consider matrix factorization (SVD/ALS) or approximate nearest neighbors for large catalogs.

## Suggested improvements

- Add evaluation: compute offline metrics (precision@k, recall@k, NDCG) and add a train/test split for recommendations.
- Replace dense similarity with approximate nearest neighbors (e.g., Faiss, Annoy) or use matrix factorization for scalability and personalization.
- Add fuzzy matching / title normalization for better user input handling.
- Containerize the app with Docker and pin dependency versions in `requirements.txt`.

## Contact

Add your contact details or repository link here.

---

If you'd like, I can also add a short 1–2 sentence resume-friendly description at the top and commit it — tell me how you'd like it phrased.
