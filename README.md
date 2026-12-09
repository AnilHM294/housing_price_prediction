House Price ML Prediction
Overview
House property price is predicted based on an array of variables that can effect house prices. These may include, amongst others, the size of the house, along with the amount of bedrooms, bathrooms and stories within; also information about whether there is parking, if the house is furnished and extra services and facilities available.

Linear Regression and Random Forest Regression are both utilised in this project. The models are then assessed and contrasted through several assessment methods in order to determine which performs more effectively.

Objectives
To investigate and comprehend the data.
To conduct Exploratory Data Analysis and represent it visually.
To recognise which variables affect a houses price.
To process both categorical and numerical data.
To construct and train models.
To assess each model.
To apply models and predict prices for as yet unprocessed house data.

Data
Filename: Housing.csv
Number of Rows: 545
Number of Columns: 13
Target Variable: price

Variables
Area
Bedrooms
Bathrooms
Stories
Mainroad
Guestroom
Basement
Hotwaterheating
Airconditioning
Parking
Prefarea
Furnishingstatus
Technologies and Toolkits
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Python-docx

Process
Data Import and Examination
Data Processing
Exploratory Data Analysis
Variable Selection and Transformation
Train Test Data division (80:20)
Model Construction
Linear Regression
Random Forest Regression
Model Assessment
Variable Significance
Price Prediction
Model Assessment
Both models were analysed and assessed by calculating their Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Square Error (RMSE) and R² Score.
ModelMAE RMSE R² Score Linear Regression 970,043.40 1,324,506.96 0.6529 Random Forest 1,012,520.00 1,389,995.74 0.6200
Optimal Model: Linear Regression

Example Prediction
A test house was analysed by the Linear Regression model. This had the following attributes:
Area: 5000
Bedrooms: 3
Bathrooms: 2
Stories: 2
Parking: 1
Furnishing Status: Semi-furnished
Predicted Price: 6,951,503.77
Exploratory Data Analysis
Included within this project are graphs such as:
Property Price
Area & Property Price
Bedrooms & Property Price
Bathrooms & Property Price

Correlation Heatmap
Furnishing Status & Property Price
Air Conditioning & Property Price
Preferred Area & Property Price
Actual and Predicted Prices
Variable Significance

Execution Process

1. Replicate this repository

```bash

git clone https://github.com/YOUR-USERNAME/House-Price-Prediction.git

```

2. Access the folder containing the project

```bash

cd House-Price-Prediction

```

3. Install relevant toolkits

```bash

pip install pandas numpy matplotlib seaborn scikit-learn python-docx

```

4. Launch either Google Colab or Jupyter Notebook, and open the notebook file.

5. Upload the Housing.csv file. Then successively run the notebook cells.

Folder Layout

```text

House-Price-Prediction/

│

├── Housing.csv

├── House_Price_Prediction.ipynb

├── House_Price_Prediction_Complete_Report.docx

├── outputs/

│ ├── 01_price_distribution.png

│ ├── 02_area_vs_price.png

│ ├── 03_bedrooms_vs_price.png

│ ├── 04_bathrooms_vs_price.png

│ ├── 05_correlation_heatmap.png

│ ├── 06_furnishing_vs_price.png

│ ├── 07_ac_vs_price.png

│ ├── 08_preferred_area.png

│ ├── 09_actual_vs_predicted.png

│ └── 10_feature_importance.png

│

└── README.md

```

This project illustrates how house price can be predicted by implementing Machine Learning regression models. After conducting data analysis, graphical presentation, processing and assessment, the Linear Regression model outperformed the Random Forest model for the given test data set.



Throughout this project I was able to further my comprehension of Python, data analysis and visualisation, as well as Machine Learning.
