project report
Based on the submitted Project notebook

1. Introduction

The Student Performance Analysis project uses Python to inspect, clean, and analyse student academic-performance data. The notebook works with student details, attendance, weekly study hours, learning-related information, and marks in five subjects.

2. Objectives

Load the student performance dataset into a Pandas DataFrame.

Inspect the dataset structure and identify missing values.

Remove duplicate student records using Student_ID.

Handle missing categorical and numerical values.

Calculate each student's average subject score.

Visualise subject-score distributions and department-wise average scores.

Merge department information and export the cleaned data.

3. Tools and Libraries

Python, Pandas, and Matplotlib are used in the notebook.

Pandas is used for reading CSV files, inspecting data, removing duplicates, filling missing values, grouping, merging, and exporting. Matplotlib is used to create the boxplot and bar chart.

4. Dataset Description

The notebook initially loads student_performance.csv. The initial dataset contains 510 rows and 16 columns. The fields include Student_ID, Name, Gender, Department, Section, Attendance_Pct, Study_Hours_Per_Week, Internet_Access, Parental_Education, Extracurricular, Math, Python, Statistics, DBMS, English, and Exam_Date.

The notebook also loads department_info.csv and merges it with the student records using the Department column. The displayed merged output includes department fields such as HOD and Block.

5. Data Cleaning and Preprocessing

Duplicate removal: Duplicate records are removed using Student_ID. The row count decreases from 510 to 500.

Gender: Missing values are replaced with the category 'Unknown'.

Parental_Education: Missing values are filled using the mode (most frequent value) of the column.

Extracurricular: Missing values are replaced with 'None'.

Numerical columns: Missing values in Attendance_Pct, Study_Hours_Per_Week, Math, Python, and English are filled using each column's median.

Completeness check: After the listed cleaning steps, the notebook output shows 500 non-null values in each of the original 16 columns.

6. Analysis and Visualisation

6.1 Average Subject Score

The notebook calculates Avg_Score for each student by taking the mean of the Math, Python, Statistics, DBMS, and English scores.

6.2 Subject Score Distribution

A boxplot is created for Math, Python, Statistics, DBMS, and English. A boxplot helps compare the spread, median, and possible outliers in the subject scores.

6.3 Department-wise Average Score

The data is grouped by Department and the mean of Avg_Score is calculated. The result is displayed as a bar chart to compare average performance across departments.

7. Department Data Merge and Output Files

The department_info.csv file is read into a second DataFrame and merged with the cleaned student data using Department as the common key and a left join. The notebook exports a cleaned file before the merge as cleaned_students_file.csv and exports the merged result as cleaned_files_stu.csv.

8. Results from the Notebook

The initial dataset contains 510 records and 16 columns.

After removing duplicate Student_ID values, 500 records remain.

The notebook fills the missing values in the specified categorical and numerical columns.

The displayed post-cleaning DataFrame information shows 500 non-null entries in all 16 original columns.

An average score is calculated across five subjects, and department-wise averages are prepared for visual comparison.

Department details are added through a left merge on Department.

9. Limitations and Further Improvements

This report is limited to the operations and outputs visible in Project01.ipynb. The notebook creates a boxplot and a department bar chart, but the saved notebook does not provide readable numerical summaries of the chart values. Therefore, this report does not claim which department or subject performs best.

Add descriptive statistics such as mean, median, standard deviation, minimum, and maximum.

Display the exact department-wise average-score table.

Add a correlation analysis between attendance, study hours, and subject scores.

Check for outliers and document any treatment applied.

Convert Exam_Date to a proper datetime data type if date-based analysis is required.

Add a final verification cell to confirm that the merged dataset has the expected row count and no unmatched departments.

10. Conclusion

The project demonstrates a basic student-performance data-analysis workflow using Python, Pandas, and Matplotlib. It imports the dataset, checks its structure, removes duplicate student IDs, handles missing values, calculates average subject scores, creates visualisations, merges department information, and exports the resulting CSV files. The notebook provides a foundation for further statistical analysis and data-driven understanding of student performance.

— End of Report —

