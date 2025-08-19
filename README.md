Dataset

The dataset is loaded from Stanford CS109
.
It contains information about Titanic passengers, such as:

Passenger class (Pclass)

Sex

Age

Fare

Number of relatives aboard

Survival status (target variable)

Steps:
1. Load and Explore Data

Load dataset using pandas.

Display shape, sample rows, and missing values.

2. Data Preprocessing

Drop irrelevant column (Name).

Feature engineering:

FamilySize = Siblings/Spouses + Parents/Children

IsAlone = 1 if FamilySize == 0 else 0

Encode categorical variable Sex (male = 0, female = 1).

Handle missing values:

Numerical features → filled with median.

Scale numerical features with StandardScaler.

One-hot encode passenger class (Pclass).

3. Train-Test Split

Split data into training (80%) and testing (20%).

4. Model Training

Train a Random Forest Classifier with 100 trees.

5. Evaluation

Metrics used:

Accuracy Score

Classification Report

Confusion Matrix

Display feature importances to see which features contribute most.
