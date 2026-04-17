
 Unit 3 Data Wrangling
Author: Amod Marathe

PRN: 25070123073

Experiment 13: Preprocessing datasets and dealing with missing values.

Summary of Python Functions & Methods Used
1. Data Inspection & Discovery
df.isna() / df.isnull(): Returns a boolean DataFrame where True indicates missing values (NaN).

df.notna(): The inverse of isna(); returns True for existing data points.

df.isna().sum(axis=1): Calculates the count of missing values per row.

2. Handling Missing Values
df.dropna(): Removes any rows (or columns) that contain at least one NaN value.

df.fillna(value): Replaces missing values with a specific constant (e.g., "0").

df.fillna(df.mean()): Imputes missing numerical data by replacing NaN with the average of that specific column.

df.replace("-", np.nan): Programmatically converts non-standard missing value placeholders (like dashes) into recognizable NaN objects.

3. Data Transformation & Type Conversion
pd.to_numeric(..., errors="coerce"): Converts column data types to numbers; invalid parsing results in NaN.

pd.to_datetime(...): Converts string-based dates into standard Python datetime objects for time-series analysis.

df["column"].str.upper(): Standardizes categorical string data by converting all characters to uppercase (e.g., "cse" to "CSE").

Conclusion
This notebook demonstrates that effective data preprocessing, specifically through the identification and imputation of missing 
values and the standardization of data types, is a critical prerequisite for accurate and reliable data analysis.
