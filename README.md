# AI-ML Assignment 6

## Student Details

**Name:** Vansheeka Jain

**Registration Number:** 23BCE11023

**Application Number:** IN26011061

**Batch Number:** 1(A)

---

# Assignment Title

Weather Condition Classification using Support Vector Machine (SVM) and Open-Meteo API

---

## Objective

The objective of this assignment is to collect weather data from the Open-Meteo API, preprocess the data, and build a Support Vector Machine (SVM) classifier to classify weather conditions into Warm and Cool categories.

---

## API Documentation

https://open-meteo.com/

Example API:

https://api.open-meteo.com/

---

## Libraries Used

- Pandas
- NumPy
- Requests
- Matplotlib
- Scikit-learn

---

## Methodology

1. Fetch weather data using Open-Meteo API.
2. Convert JSON response into a Pandas DataFrame.
3. Create a Weather_Class target variable.
4. Check missing values.
5. Remove unnecessary columns.
6. Encode the target variable.
7. Split the dataset into training and testing sets.
8. Standardize the features.
9. Train an SVM classifier using the RBF kernel.
10. Predict the weather class.
11. Evaluate the model using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

---

## Results

The SVM classifier successfully classified weather conditions into Warm and Cool categories.

Evaluation Metrics:

- Accuracy : 0.9821428571428571
- Precision : 0.975
- Recall : 0.9873417721518988
- F1 Score : 0.9811320754716981
- Confusion Matrix

---

## Conclusion

The Support Vector Machine classifier achieved high classification performance after feature scaling. Feature scaling significantly improved the effectiveness of the SVM algorithm because it is distance-based. SVM is effective for non-linear classification problems using kernel functions but may require more computational resources on larger datasets.

---

## Repository Structure

```
Assignment-6/
│── Assignment-6.ipynb
│── README.md
```
