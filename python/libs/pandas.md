# 🐼 Pandas

This guide will walk you through the essentials of using **Pandas**, the most popular data analysis library in Python — and take it a step further with more powerful filtering and CRUD-style operations.

---

## 📦 What Is Pandas?

Pandas is an open-source Python library designed for **data manipulation and analysis**. It makes working with structured data **fast, flexible, and intuitive** — especially if you're dealing with CSV files, Excel sheets, SQL tables, JSON, or APIs.

The two core data structures in Pandas are:

- `Series`: A 1D labeled array (like a column)
- `DataFrame`: A 2D labeled data structure (like a full spreadsheet or SQL table)

---

## 📊 What Is a DataFrame?

A **DataFrame** is a two-dimensional, tabular data structure with labeled rows and columns. Think of it as a Python-native spreadsheet — but way more powerful and programmable.

### ✅ Key Features:

- Label-based indexing
- Column-wise and row-wise operations
- Support for mixed data types
- Fast, vectorized operations (built on NumPy)

---

## 📌 Example DataFrame

```python
import pandas as pd

data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35],
    'Country': ['USA', 'Canada', 'UK']
}

df = pd.DataFrame(data)
print(df)
````

**Output:**

```
     Name  Age Country
0   Alice   25     USA
1     Bob   30  Canada
2 Charlie   35      UK
```

---

## 📥 Loading a DataFrame

```python
df = pd.read_csv('data.csv')        # Load from CSV
df = pd.read_excel('data.xlsx')     # Load from Excel
df = pd.DataFrame(data_dict)        # Load from dictionary
```

---

## 🔍 Exploring a DataFrame

```python
df.head()        # First 5 rows
df.tail()        # Last 5 rows
df.info()        # Column types and non-null values
df.describe()    # Summary stats
df.columns       # Column names
df.index         # Row indices
```

---

## 🎯 Accessing & Filtering Data

### 📎 Basic Access

```python
df['Age']                  # Single column
df[['Name', 'Age']]        # Multiple columns
df.iloc[0]                 # First row by position
df.loc[0]                  # First row by label
```

### 🧪 Conditional Filtering (Boolean masks)

```python
df[df['Age'] > 30]                          # Age over 30
df[df['Country'] == 'USA']                 # Country match
df[(df['Age'] > 25) & (df['Country'] == 'UK')]  # Multiple conditions
```

### 🎯 Advanced Filtering

```python
df[df['Name'].str.startswith('A')]         # Names starting with A
df[df['Country'].isin(['USA', 'UK'])]      # Match multiple values
df[~df['Country'].isin(['Canada'])]        # NOT condition
```

---

## 🔁 CRUD Operations in Pandas

### ✅ Create (Insert Rows)

```python
new_row = pd.DataFrame([{'Name': 'Diana', 'Age': 28, 'Country': 'Germany'}])
df = pd.concat([df, new_row], ignore_index=True)
```

### 🕵️ Read (Access Data)

```python
df.loc[df['Name'] == 'Alice']
df.iloc[2]
```

### ✏️ Update (Modify Values)

```python
df.loc[df['Name'] == 'Bob', 'Age'] = 31             # Update Bob's age
df['Country'] = df['Country'].str.upper()           # Convert all country names to uppercase
```

### ❌ Delete (Drop Data)

```python
df = df.drop(2, axis=0)                             # Drop row with index 2
df = df[df['Name'] != 'Alice']                      # Drop rows where name == Alice
df = df.drop('Age', axis=1)                         # Drop 'Age' column
```

---

## 🧹 Cleaning Data

```python
df.isnull().sum()                          # Count missing values
df.dropna(inplace=True)                   # Drop rows with missing values
df.fillna({'Age': 0}, inplace=True)       # Fill missing Age values with 0
df.rename(columns={'Age': 'Years'}, inplace=True)   # Rename column
df['Years'] = df['Years'].astype(float)   # Convert column to float
```

---

## 📊 Analyzing Data

```python
df['Country'].value_counts()                       # Count occurrences
df.groupby('Country')['Age'].mean()                # Average age per country
df.sort_values(by='Age', ascending=False)          # Sort by Age descending
```

---

## 💾 Saving Data

```python
df.to_csv('cleaned_data.csv', index=False)
df.to_excel('output.xlsx', index=False)
```

----

## Quick Guide

```py
import pandas as pd

data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eva'],
    'Age': [25, 30, 35, 40, 45],
    'City': ['New York', 'Los Angeles', 'Chicago', 'Houston', 'Phoenix']
}

df = pd.DataFrame(data)
df1 = pd.DataFrame(list(data.values()), columns=data.keys())
df.set_index('Name', inplace=True) # Set 'Name' column as the index

df2 = pd.read_csv('data.csv') # Read data from a CSV file

df.shape # (5, 3) (5 rows, 3 columns)
df.info() # Display information about the DataFrame
df.head() # Display the first 5 rows
df.head(2) # Display the first 2 rows
df.tail() # Display the last 5 rows
df.tail(2) # Display the last 2 rows
df.sample(2) # Randomly sample 2 rows from the DataFrame
df.describe() # Display summary statistics for numerical columns

df.columns() # Index(['Name', 'Age', 'City'], dtype='object') (column names)
df['Age'] # Access the 'Age' column
df[['Name', 'City']] # Access multiple columns
df[df['Age'] > 30] # Filter rows where 'Age' is greater than 30
df[df['City'].isin(['New York', 'Chicago'])] # Filter rows where 'City' is either 'New York' or 'Chicago'
df[df['Name'].str.startswith('A')] # Filter rows where 'Name' starts with 'A'
df['Age'].max() # 45 (maximum age)
df['Age'].mean() # 35 (mean age)
df['Age'].median() # 35 (median age)

df[2:4] # Access rows by index (rows 2 and 3)

df.sort_values(by='Age') # Sort the DataFrame by 'Age' in ascending order
df.loc[0] # Access the first row using label-based indexing
df.iloc[0] # Access the first row using integer-based indexing

df.isna() # Check for missing values in the DataFrame
df.isnull() # Check for null values in the DataFrame
df.isnull().sum() # Count the number of missing values in each column

df.dropna() # Drop rows with missing values

df.fillna(0) # Fill missing values with 0
df.fillna(method='ffill') # Forward fill missing values
df.fillna(method='bfill') # Backward fill missing values
df['Age'].fillna(df['Age'].mean()) # Fill missing values in 'Age' column with the mean age
df['City'].fillna(df['City'].mode()[0]) # Fill missing values in 'City' column with the most frequent city

df1.join(df2, left_on='Name', right_on='Name', how='inner') # Join df1 and df2 on 'Name' column using inner join
df1.merge(df2, on='Name', how='left') # Merge df1 and df2 on 'Name' column using left join
df1.merge(df2, on='Name', how='right') # Merge df1 and df2 on 'Name' column using right join
df1.merge(df2, on='Name', how='outer') # Merge df1 and df2 on 'Name' column using outer join
pd.concat([df1, df2], join='outer', axis=0) # Concatenate df1 and df2 vertically (stacking rows)
```
