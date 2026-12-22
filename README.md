# Emotion chatbot (Flask + scikit-learn)

A small web chatbot that guesses the emotion in a message (happy, sad, angry, fear, surprise, love or neutral) and sends back a matching reply.

**Live demo:** [emotion-chatbot-pearl.vercel.app](https://emotion-chatbot-pearl.vercel.app)

## How it works

1. The text is lower-cased and stripped of URLs and punctuation.
2. TF-IDF features go into a logistic regression classifier (`nlp_utils.py`).
3. The predicted emotion picks one of seven fixed replies (`app.py`).

If the message has no word the model knows, it answers "neutral" instead of guessing.

**Limits:** the model is trained on about 60 short example sentences, so it only recognises simple, direct wording. It is a learning project, not a support tool.

## Run it

```bash
pip install -r requirements.txt
python app.py            # http://localhost:5000
```

Delete `model/emotion_model.pkl` to retrain from `model/emotion_dataset_sample.csv` on the next start.

`POST /chat` takes `{"message": "I feel lonely"}` and returns `{"emotion": "sad", "reply": "..."}`.
