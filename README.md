# ml-restaurant-cancellations

Machine Learning Project – Predicting Restaurant Booking Cancellations 

Title: Predicting Restaurant Booking Cancellations Using Machine Learning
Dataset: 1.34M bookings (January–March 2022) from BokaBord (WaiterAid system)

Overview
This project investigates whether machine learning models can accurately predict restaurant booking cancellations. Using a large dataset of over 1.3 million bookings, the study explored data cleaning, preprocessing, and applying various models in Scikit-Learn (kNN, Logistic Regression, Decision Trees, Random Forests, MLP Classifier).
Key Insights:
Data preprocessing and balancing were essential (original dataset was highly imbalanced, <0.25% cancellations).
Initial models showed >99% accuracy but failed to predict cancellations due to bias.
After balancing the dataset (50/50 cancellations vs. non-cancellations), models performed much more reliably.
Decision Tree Classifier recommended as the most scalable and effective model.

Business Value
Accurately predicting booking cancellations could help restaurants:
Optimize staffing and reduce food waste.
Improve customer satisfaction with better demand planning.
Strengthen cancellation policies and overbooking strategies.

Conclusion
Machine learning holds strong potential for the restaurant industry, especially in managing uncertainty and efficiency in operations. While perfect accuracy is impossible, predictive models can serve as valuable decision-support tools.
