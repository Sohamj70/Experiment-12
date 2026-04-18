# **Experiment 12: Categorical Data Analysis Using Python**
 ### **Aim**
To study and perform categorical data analysis using Python’s Pandas library, including:

- Frequency distribution
- Percentage analysis
- Cross-tabulation
- Grouping
- Filtering
- Sorting of categorical variables across two datasets
- Dataset Note

This experiment uses an external dataset:
Exp12_data.csv (included in the repository)
If there are issues accessing the dataset, raw data for Dataset 1 is provided in the document.

### **Theory**
What is Categorical Data?
Categorical data represents information that can be divided into distinct groups or labels. Unlike numerical data, it describes qualities rather than measurable quantities.

Types of Categorical Data
- Nominal Data
- Categories with no inherent order
- Examples: Gender, Department, Country
- Ordinal Data
- Categories with meaningful order
- Examples: Grades (A, B, C), Ratings (Poor, Average, Good, Excellent)
Dataset 1: Student Data Analysis
- Load Dataset
- import pandas as pd
- df = pd.read_csv("Expt11.csv")
Operations
1. Frequency Distribution
   df['Grade'].value_counts()
   Counts occurrences of each grade
   Helps understand performance distribution
2. Department-wise Count
   df['Department'].value_counts()
   Shows number of students in each department
3. Percentage Distribution
   df['Grade'].value_counts(normalize=True) * 100
   Converts frequency into percentage
4. Gender Count
   df['Gender'].value_counts()
   Counts male and female students
5. Cross-Tabulation: Gender vs Grade
   pd.crosstab(df['Gender'], df['Grade'])
   Shows relationship between gender and grades
6. Cross-Tabulation: Department vs Gender
   pd.crosstab(df['Department'], df['Gender'])
   Analyzes gender distribution per department
7. Cross-Tabulation: Department vs Grade
   pd.crosstab(df['Department'], df['Grade'])
   Shows grade distribution across departments
8. Normalized Cross-Tabulation
    pd.crosstab(df['Department'], df['Grade'], normalize='index') * 100
Converts counts into percentages
Normalization options:
- True or 'all' → entire table
- 'index' → row-wise
- 'columns' → column-wise
9. Grouping Data
df.groupby('Department')['Grade'].value_counts()
Groups by department
Counts grade distribution within each group
Dataset 2: E-Commerce Data Analysis
Create Dataset
data = {
    'Order_ID': ['O1','O2','O3','O4','O5','O6','O7','O8','O9','O10'],
    'Category': ['Electronics','Clothing','Electronics','Grocery','Clothing',
                 'Electronics','Grocery','Clothing','Electronics','Grocery'],
    'Payment_Method': ['UPI','Card','UPI','Cash','Card',
                       'UPI','Cash','Card','UPI','Cash'],
    'Delivery_Type': ['Express','Standard','Express','Standard','Express',
                      'Standard','Express','Standard','Express','Standard'],
    'Customer_Type': ['New','Returning','Returning','New','Returning',
                      'New','Returning','New','Returning','New']
}

df = pd.DataFrame(data)
Operations
1. Category Frequency
df['Category'].value_counts()
Counts orders per category
2. Payment Method Frequency
df['Payment_Method'].value_counts()
Shows most used payment methods
3. Percentage Distribution
df['Payment_Method'].value_counts(normalize=True) * 100
Displays proportional usage
4. Filtering Data
df[df['Category'] == 'Electronics']
Filters rows based on condition
5. Sorting Data
df.sort_values(by='Category')
Sorts dataset alphabetically
6. Unique Values
df['Category'].unique()
Returns distinct categories
7. Number of Unique Values
df['Category'].nunique()
Returns count of unique categories
8. Cross-Tabulation: Category vs Payment Method
pd.crosstab(df['Category'], df['Payment_Method'])
Shows relationship between category and payment method
9. Multi-Column Grouping
df.groupby(['Category', 'Payment_Method']).value_counts()
Groups by multiple columns
Provides detailed frequency breakdown
Key Concepts Covered
Categorical data types: Nominal and Ordinal
Frequency distribution using value_counts()
Percentage analysis using normalize=True
Cross-tabulation using pd.crosstab()
Data grouping using groupby()
Filtering using conditions
Sorting using sort_values()
Unique value analysis using unique() and nunique()
### **Conclusion**

In this experiment, categorical data analysis was performed using the Pandas library in Python across two datasets:

Student academic dataset
E-commerce orders dataset

The following techniques were applied:

Frequency and percentage analysis
Cross-tabulation with normalization
Grouping, filtering, and sorting
Unique value and cardinality analysis

These techniques are fundamental in data science and help extract meaningful insights from categorical data for better decision-making.
