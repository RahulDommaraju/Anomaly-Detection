# Anomaly Detection in Network Traffic Data using Machine Learning

## Overview

This project focuses on detecting anomalies in network traffic data using statistical and machine learning techniques. The dataset contains features such as date, time, application category, application content, bytes sent, and bytes received.

The objective is to identify abnormal usage patterns and provide interpretable insights into unusual behavior using multiple anomaly detection approaches.

---

## Problem Statement

Modern network environments generate large volumes of traffic data. Detecting abnormal behavior manually is difficult and inefficient. Automated anomaly detection helps identify suspicious activity such as unusual bandwidth usage, unexpected application access, or irregular traffic spikes.

This project applies statistical and machine learning techniques to detect anomalies in structured network usage data.

---

## Dataset Description

The dataset contains the following features:

- Date
- Time
- Application Category
- Application Content
- Bytes Sent
- Bytes Received

These features are used to identify deviations from normal traffic behavior.

---

## Techniques Used

The following anomaly detection methods are implemented:

### 1. Interquartile Range (IQR) Method

Detects anomalies by identifying values outside the normal spread of the dataset.

Steps:

- Compute Q1 (25th percentile)
- Compute Q3 (75th percentile)
- Calculate IQR = Q3 − Q1
- Define lower and upper bounds
- Detect outliers outside the range

---

### 2. Z-Score Method

Measures how far a data point deviates from the mean in terms of standard deviations.

Formula:

Z = (X − μ) / σ

Data points with high absolute Z-score values are classified as anomalies.

---

### 3. Isolation Forest Algorithm

A machine learning algorithm designed specifically for anomaly detection.

Key advantages:

- Works well with large datasets
- Detects multidimensional anomalies
- Requires no labeled data
- Efficient and scalable

---

## Project Workflow

1. Load dataset
2. Perform data preprocessing
3. Handle missing values
4. Convert categorical features if required
5. Apply IQR-based anomaly detection
6. Apply Z-score-based anomaly detection
7. Apply Isolation Forest model
8. Compare detected anomalies across methods
9. Interpret abnormal traffic behavior

---

## Tools and Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Results

The implemented methods successfully identify unusual traffic patterns based on:

- Abnormally high data transmission
- Unexpected application usage
- Significant deviation from average behavior

Isolation Forest provides more robust anomaly detection compared to statistical methods for multidimensional datasets.

---

## Applications

This system can be used in:

- Network security monitoring
- Intrusion detection systems
- Enterprise traffic analysis
- IoT traffic monitoring
- Behavioral analytics
- Cybersecurity threat detection

---

## Future Improvements

Possible enhancements include:

- Real-time anomaly detection pipeline
- Integration with streaming data systems
- Deployment using cloud platforms
- Visualization dashboards
- Deep learning-based anomaly detection
- Automated alert generation system

---

## Conclusion

This project demonstrates the effectiveness of combining statistical techniques and machine learning algorithms to detect anomalies in network traffic datasets. The comparative approach improves reliability and provides deeper insight into abnormal system behavior.
