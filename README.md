# 🔤 Next Word Prediction with LSTM

A deep learning project that predicts the next word in a sequence using a stacked LSTM model trained on Shakespeare's *Hamlet*. Includes a live interactive web app built with Streamlit.

---

## 🚀 Demo

Enter any sequence of words and the model predicts the most likely next word — trained entirely on Shakespearean English.

```
Input:  "To be or not to"
Output: "be"

Input:  "How are"
Output: "i"
```

---

## 🧠 Model Architecture

The model is a stacked LSTM network with the following layers:

| Layer          | Output Shape     | Parameters |
|----------------|------------------|------------|
| Embedding      | (None, 13, 100)  | 481,800    |
| LSTM (150)     | (None, 13, 150)  | 150,600    |
| Dropout (0.2)  | (None, 13, 150)  | 0          |
| LSTM (100)     | (None, 100)      | 100,400    |
| Dense (softmax)| (None, 4818)     | 486,618    |

**Total Parameters:** 1,219,418 (~4.65 MB)  
**Optimizer:** Adam  
**Loss:** Categorical Crossentropy  
**Epochs:** 100  
**Train Accuracy:** ~65.5%

---

## 📂 Project Structure

```
├── experiments.ipynb        # Model training, preprocessing & experimentation
├── app.py                   # Streamlit web app
├── next_word_lstm.keras     # Saved LSTM model
├── tokenizer.pickle         # Saved tokenizer
└── Hamlet.txt               # Training corpus (Shakespeare's Hamlet)
```

---

## ⚙️ How It Works

1. **Dataset** — Shakespeare's *Hamlet* is loaded from the NLTK Gutenberg corpus (~4,818 unique words).
2. **Tokenization** — Text is tokenized and converted to integer sequences.
3. **N-gram Sequences** — Input sequences are built line by line using n-gram windowing.
4. **Padding** — All sequences are pre-padded to a max length of 13.
5. **Training** — The stacked LSTM is trained with an 80/20 train-test split.
6. **Prediction** — Given an input phrase, the model outputs the word with the highest softmax probability.

---

## 🖥️ Running the App

### 1. Clone the repository

```bash
git clone https://github.com/NoNickname69/<repo-name>.git
cd <repo-name>
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch the Streamlit app

```bash
streamlit run app.py
```

---

## 📦 Requirements

```
tensorflow
streamlit
numpy
nltk
scikit-learn
```

> Make sure `next_word_lstm.keras` and `tokenizer.pickle` are present in the root directory before running the app.

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-%23FE4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

---

## 📈 Training Results

The model was trained for 100 epochs. Training accuracy reached ~65.5% on the Hamlet corpus. The model is intentionally overfit to the training text, making it best suited for generating Shakespearean-style word predictions.

---

## 🔮 Future Improvements

- [ ] Add Early Stopping to prevent overfitting
- [ ] Experiment with GRU architecture (notebook includes a starter cell)
- [ ] Train on a larger and more diverse corpus
- [ ] Add multi-word prediction (predict next N words)
- [ ] Deploy on Streamlit Cloud / Hugging Face Spaces

---

## 👨‍💻 Author

**Dayyan** — [@NoNickname69](https://github.com/NoNickname69)  
ECE Student | AI/ML Enthusiast

---

> *"To be, or not to be — that is the question the model answers."*
