# How to run the emotion chatbot

## Quick start

### Option 1: Use the live demo

Open [emotion-chatbot-pearl.vercel.app](https://emotion-chatbot-pearl.vercel.app). The first message can take a few seconds while the server wakes up.

### Option 2: Run it on your computer

1. Open a terminal in the project folder
2. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the app:
   ```bash
   python app.py
   ```
4. Open `http://localhost:5000` in your browser

Press `Ctrl+C` in the terminal to stop it.

### Option 3: Use the batch file (Windows)

Install the packages as above, then double-click `start_chatbot.bat` in the project folder.

## 🎮 How to Use

1. Type a message expressing an emotion
2. Click "Send" or press Enter
3. The chatbot will:
   - Detect the emotion (happy, sad, angry, fear, surprise, love, neutral)
   - Respond empathetically based on that emotion

## 📝 Test Examples

Try these messages to see different emotions:

- **Happy**: "I am so happy today!" or "This is amazing!"
- **Sad**: "I feel so sad" or "This makes me cry"
- **Angry**: "I am furious about this" or "This pisses me off"
- **Fear**: "I am scared" or "This is terrifying"
- **Surprise**: "Wow, unbelievable!" or "I didn't expect that"
- **Love**: "I adore you" or "I love you so much"
- **Neutral**: "Okay" or "I see"

## 🔧 Technical Details

- **Backend**: Flask web server (Python)
- **NLP**: TF-IDF vectorization + Logistic Regression
- **Model**: Auto-trains on first run (saved to `model/emotion_model.pkl`)
- **UI**: Responsive HTML/CSS with JavaScript
- **Data**: 60+ emotion samples in CSV

## 📁 Project Files

- `app.py` - Flask web server
- `nlp_utils.py` - Emotion detection model
- `templates/index.html` - Web UI
- `static/style.css` - Styling
- `model/emotion_dataset_sample.csv` - Training data
- `requirements.txt` - Python packages

## 🐛 Troubleshooting

**Server won't start?**
- Make sure Python is installed: `python --version`
- Install dependencies: `pip install -r requirements.txt`

**Port 5000 already in use?**
- Stop other applications using port 5000
- Or change the port in the last line of `app.py`

**Model not training?**
- Delete `model/emotion_model.pkl`
- Restart the app to retrain
