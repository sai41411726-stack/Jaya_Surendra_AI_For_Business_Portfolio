# Applied AI Solutions for Business and Technology

**Student Name:** Jaya Surendra Sai Pidikiti<br>
**University:** Southwest Baptist University<br>
**Course:** 2026 Fall Term Applied AI: Sol Bus & Tech (CIS-5523-HYB2C)<br>

---

## Reflection

This course gave me practical experience in applying Artificial Intelligence and Machine Learning to business and technology problems. Across seven projects, I worked through the whole machine learning workflow: exploring and preparing data, training models, evaluating them, tuning them and explaining the results in plain language.

I started with an end-to-end regression project on California housing data. After that I worked through Classification, Support Vector Machines, Decision Trees, Dimensionality Reduction, Artificial Neural Networks and Natural Language Processing.

The main lessons I took from the projects are these:

- **Accuracy alone is not enough.** My MNIST digit-3 classifier had a mean cross-validation accuracy of about 95.8%, but its recall was only about 65.5% (precision 91.1%, F1-score 76.2%, ROC-AUC 0.96). I learned to read the confusion matrix and the precision/recall trade-off before trusting a model.
- **Overfitting is easy to miss.** In Project 1, the Decision Tree had a training RMSE of 0 but a cross-validated RMSE of about $66,367. Cross-validation showed me that it had memorized the training data.
- **Tuning improves results.** The Random Forest's mean RMSE of about $46,938 fell to about $43,616 with GridSearchCV and to about $42,107 with RandomizedSearchCV.
- **Preprocessing is as important as the model.** Feature scaling and pipelines were necessary for the SVM classifiers on the Wine dataset, and text preprocessing was necessary for the SMS spam model.
- **Dimensionality reduction saves time.** PCA reduced the SGDClassifier training time on MNIST from about 3 minutes 48 seconds to about 41 seconds, and t-SNE gave much clearer visual clusters of the digits.
- **Neural networks can be very accurate.** My Keras network classified handwritten digits with about 97% accuracy on the test set, and my SMS spam classifier reached about 98.6% test accuracy.

Along the way I also became more comfortable with Python, Google Colab and the main libraries: NumPy, Pandas, Matplotlib, Scikit-learn and TensorFlow/Keras.

## AI Statement

I used Generative AI tools as a learning assistant, not as a replacement for my own work. Depending on the assignment, I used Gemini to :

- clarify assignment instructions and the expected report structure
- understand concepts that were hard to follow at first (for example perceptrons, PCA versus t-SNE, kernelized SVMs and Bag-of-Words)
- understand what the Python code and its outputs were doing
- identify the causes of coding errors and find fixes

I completed the notebooks, the analysis and the written explanations myself. The results and charts in my notebooks were produced by running Python and scikit-learn/TensorFlow code, and AI did not create or invent any of them. I reviewed the code, the outputs and the explanations carefully, and I take full responsibility for my final submissions.

## Projects Completed in This Course

### Project 1 – Chapter 2: End-to-End Machine Learning Project
A written report based on the California housing notebook. It covers data exploration with maps and scatter plots, geographic cluster features, and a comparison of Linear Regression, Decision Tree and Random Forest models using 10-fold cross-validation. I then tuned the model with GridSearchCV and RandomizedSearchCV. My best cross-validated RMSE was about $42,107.

### Project 2 – Chapter 3: Classification
Built a binary classifier on the MNIST dataset that predicts whether a digit is a 3. I evaluated it with cross-validation accuracy, precision, recall, F1-score, a confusion matrix and the ROC curve with its AUC score.

### Project 3 – Chapter 5: Support Vector Machines
Trained linear (LinearSVC) and kernelized (RBF SVC) classifiers on the Wine dataset. I used `StandardScaler` pipelines and RandomizedSearchCV to tune `C` and `gamma`, and I also tried an SVM for regression. I compared the actual and predicted classes in a chart.

### Project 4 – Chapter 6: Decision Trees
Studied how Decision Trees and Random Forests make predictions by splitting data on conditions. I looked at overfitting and at real-world uses such as loan approval and disease prediction.

### Project 5 – Chapter 8: Dimensionality Reduction
Applied PCA and t-SNE to the MNIST dataset and compared model training before and after reducing the dimensions.

### Project 6 – Chapter 10: Artificial Neural Networks
Built a Keras Sequential neural network to classify handwritten digits. It reached about 97% accuracy on the test set. I also wrote about what a perceptron is, the drawbacks of ANNs and their business uses.

### Project 7 – Chapter 16: Natural Language Processing
Built an SMS spam detector covering data exploration, text preprocessing and tokenization, Bag-of-Words with `CountVectorizer`, and a TensorFlow neural network. It reached about 98.6% accuracy on the test set (949 of 954 ham messages and 150 of 161 spam messages classified correctly).

## Technologies and Tools Used

- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Natural Language Processing techniques (tokenization, Bag-of-Words)
- GitHub

## Link to Project Notebooks and Documents

All my completed work, including the Project 1 report and the six project notebooks, is organized in my Google Drive portfolio folder.

[**View My Applied AI Portfolio – Google Drive**](https://drive.google.com/drive/folders/1hT1Gjs7eB5VOk5cmyPZqYVcwVArT19Ju?usp=sharing)

---

## Conclusion

Completing these seven projects helped me connect machine learning theory with hands-on programming. Each assignment built on the last, and my technical knowledge improved step by step. I can now choose a suitable algorithm, train and evaluate it properly, and explain what the results mean for a business decision.

This course has increased my interest in Artificial Intelligence and its applications in business and technology. I look forward to using these skills in future projects and real-world work.

**Thank you for visiting my Applied AI Learning Portfolio!**
