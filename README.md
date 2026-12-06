# Polynomial-Regression-from-Scratch
Polynomial Regression from Scratch: Predicting Building Heating &amp; Cooling Loads with Gauss-Newton and Cross-Validation | Python, NumPy

Implemented polynomial regression from scratch in Python (NumPy linear algebra, no ML library for the model) to predict the heating and cooling loads of simulated buildings from eight design features, with cross-validation to choose the polynomial degree. On the data it was fitted to, mean absolute error was 0.78 (heating) and 1.45 (cooling).

# CONTEXT
The data is the Tsanas and Xifara (2012) energy efficiency set: 768 simulated buildings, eight inputs (compactness, surface, wall and roof area, height, orientation, glazing area and distribution) and two outputs.

# MY ROLE
I wrote every function and the report.

# WHAT I DID
• Built a multivariate polynomial model for any degree, and a function that sizes its parameter vector
• Linearised it with a finite-difference Jacobian and solved a regularised normal-equation update, iterated 100 times
• Compared degrees 0 to 2 with 5-fold cross-validation for each target; degree 2 won for both
• Plotted predicted against actual loads and computed mean absolute error and correlation
• Compared the results with the published random forest figures (0.51 and 1.42)

# RESULTS
• Degree 2 selected for heating and cooling loads
• In-sample MAE: heating 0.78, cooling 1.45 (about 2% and 4% of the load range); correlation 0.995 and 0.981
• Cooling errors grow with load, while heating errors form a tighter band

# TECH STACK
Python, NumPy, pandas, scikit-learn (KFold only), seaborn, Matplotlib
