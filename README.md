# NLP_BERT_Model (paper trading copy)

Robert's fine-tuned BERT sentiment classifier from the NLP + Finance project (instructor Jose Reyes).
Labels: 0 = negative, 1 = neutral, 2 = positive.

Weights are stored in half precision and split into chunks under 50 MB so they fit in a normal git repo.
`bert_sentiment.py` runs the model in pure NumPy (no PyTorch): `pip install numpy safetensors tokenizers`, then

    python3 bert_sentiment.py model "headline one" "headline two"

Used by Claude's paper trading check-ins to score news headlines and social posts.
