# Interquartile Range (IQR) Outlier Detection

This repository demonstrates how to identify and handle outliers in a dataset using the **Interquartile Range (IQR)** method. The analysis is performed using Python in a Jupyter Notebook environment, focusing on engineering feature distributions and preparing data for robust machine learning modeling.

##  Project Overview

Outliers can significantly skew the results of data analysis and machine learning models. This project explores a dataset containing student performance metrics (`cgpa`, `placement_exam_marks`) and placement status. 

It showcases:
*   Exploratory Data Analysis (EDA) using visualizations to identify skewed vs. normally distributed data.
*   Implementation of the IQR technique to establish lower and upper bounds for detecting anomalies.
*   Data trimming/capping techniques to handle detected outliers.

##  Dataset Structure

The project utilizes a dataset named `placement (1).csv` with the following key features:
*   `cgpa`: Student's Cumulative Grade Point Average.
*   `placement_exam_marks`: Marks obtained in the placement exam (highly skewed distribution, ideal for IQR analysis).
*   `placed`: Binary target variable indicating placement success ($1$ for placed, $0$ for not placed).

##  Tech Stack & Dependencies

The project is built using Python and the following core data science libraries:
*   **NumPy:** For numerical operations.
*   **Pandas:** For data manipulation and structural analysis.
*   **Matplotlib & Seaborn:** For plotting statistical distributions and data visualization.

## 📈 Key Methodology

For skewed distributions like `placement_exam_marks`, standard Z-score methods aren't reliable. Instead, we implement the **IQR Method**:

1. **Calculate Percentiles:** Find the 25th percentile (Q_1) and 75th percentile (Q_3) of the target feature.
2. **Compute IQR:** Calculate the Interquartile Range using the formula:
     {IQR} = Q_3 - Q_1
3. **Define Limits:** Establish the upper and lower boundaries to identify anomalies:
   *  {Lower Limit} = Q_1 - 1.5 
   *  {Upper Limit} = Q_3 + 1.5 
4. **Handle Outliers:** Filter out (trim) or cap the data points that fall outside these established limits to prevent skewed analysis.

##  Key Insights

Based on the Exploratory Data Analysis (EDA) of the dataset features:
*   **Feature Distribution Analysis:** The `cgpa` feature closely follows a normal distribution, making standard deviation or Z-score methods highly effective for its outlier detection. Conversely, `placement_exam_marks` exhibits a heavily right-skewed distribution.
*   **Algorithmic Selection:** Utilizing the IQR method ensures that data pruning or capping on the skewed `placement_exam_marks` feature is based on robust median and quartile statistics rather than error-prone mean variances.
*   **Data Integrity Baseline:** Establishing robust lower and upper limits successfully isolates extreme data points (anomalies) without stripping away the core underlying patterns of student placement success.

##  Future Impact

*   **Improved Model Accuracy:** Preprocessing features with the IQR technique eliminates extreme noise, preventing machine learning algorithms (such as Linear Regression or Logistic Regression) from generating biased coefficients.
*   **Reliable Feature Engineering Pipeline:** This methodology serves as a reusable template for automated data engineering pipelines where incoming numerical features display non-Gaussian distributions.
*   **Data-Driven Predictive Analytics:** Cleaner training sets yield highly dependable predictive models, allowing academic institutions to better forecast placement outcomes based on authentic student performance profiles.
