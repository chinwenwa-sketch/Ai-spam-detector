💌 AI Spam Detector

An intelligent SMS classification web application built with Python,
Machine Learning, and Streamlit. The app analyses text messages and
predicts whether each message is Spam or Ham (Safe) using a
trained Naive Bayes model and TF-IDF text features.

✨ Features

• Message Analysis: Enter an SMS message and classify it as Spam
or Ham.
• Prediction Confidence: View the model’s confidence for each
prediction.
• Dashboard: Monitor total messages analysed, spam detected, and
safe messages.
• Analytics: Visualise spam and safe message activity.
• History: Review previous predictions in a table.
• CSV Export: Download prediction history as a CSV file.
• Clear History: Clear the saved session history.
• Premium Interface: Dark-themed interface with custom CSS
styling.

🧠 Machine Learning

The project uses a Multinomial Naive Bayes classifier with TF-IDF
(Term Frequency–Inverse Document Frequency) vectorisation.

Model workflow

1. Load and clean the SMS dataset.
2. Remove duplicate records.
3. Convert message text into numerical TF-IDF features.
4. Split the data into training and testing sets.
5. Train the Multinomial Naive Bayes model.
6. Evaluate the model.
7. Save the trained model and vectoriser for use in the Streamlit app.

Model performance

The final model achieved approximately 96.91% accuracy on the test
set.

> Accuracy is an evaluation metric, not a guarantee that every message
> will be classified correctly.

🛠️ Technologies Used

• Python
• Streamlit
• Scikit-learn
• Pandas
• NumPy
• Matplotlib
• Joblib

📁 Project Structure

AI-Spam-Detector/
│
├── app.py
├── spam_model.pkl
├── tfidf_vectorizer.pkl
├── requirements.txt
└── README.md

Your actual filenames may differ. Keep the model and vectoriser
filenames consistent with the paths used in the application code.

⚙️ Installation and Setup

1. Clone the repository

git clone https://spam-detector-machine.streamlit.app/

2. Open the project folder

cd AI-Spam-Detector

3. Create a virtual environment (recommended)

python -m venv venv

Activate it:

Windows

venv\Scripts\activate

macOS / Linux

source venv/bin/activate

4. Install dependencies

pip install -r requirements.txt

5. Run the application

streamlit run app.py

Streamlit will provide a local URL in your terminal. Open that URL in
your browser to use the application.

📩 How to Use

1. Launch the application.
2. Open Message Analysis from the navigation menu.
3. Enter or paste an SMS message into the text area.
4. Select Analyze.
5. View the Spam or Ham prediction and its confidence.
6. Visit the Dashboard, Analytics, or History sections to explore
activity.

🔐 Model Files

The application loads two saved files:

• spam_model.pkl — the trained classification model.
• tfidf_vectorizer.pkl — the fitted TF-IDF vectoriser used to
transform messages before prediction.

Both files must be available at the paths expected by the application.
Only load .pkl files from trusted sources.

🚀 Future Improvements

• Deploy the application online.
• Add more test messages and evaluate performance on new data.
• Improve detection of new and evolving spam patterns.
• Add persistent storage so history remains available after the app
session ends.
• Add further model evaluation metrics, such as precision, recall, and
F1-score.

👨‍💻 Developer

Chukwu Chinwenwa Bibian

AI & Machine Learning Project

────────

If you find this project useful, feel free to star the repository and
share your feedback.
