# Email Spam Detection

A Machine Learning project that classifies messages as **Spam** or **Ham** (not spam) using Natural Language Processing.

## Dataset
SMS Spam Collection from Kaggle, containing 5,572 labeled messages.

## How It Works
1. Load and clean the dataset
2. Convert text into numbers using TF-IDF Vectorizer
3. Train a Multinomial Naive Bayes classifier
4. Evaluate the model on unseen test data
5. Save the trained model for later use

## Result
- **Accuracy: 97%** on the test set (1,115 messages)

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Tkinter (for the desktop interface)

## How to Run
```bash
pip install pandas scikit-learn
python train.py
python app.py
