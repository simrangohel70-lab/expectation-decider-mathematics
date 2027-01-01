# 🎯 Expectation Decider – Probability & Statistics

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Used-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

Expectation Decider is a Mathematics and Advanced Statistics project based on Probability concepts.

In this project, I created and analysed a dataset of **200 students** using Python. I completed all 7 questions with theoretical explanations, mathematical formulas and practical implementation in Jupyter Notebook.

## 🎯 Project Objectives

- Understand basic probability concepts.
- Calculate empirical and theoretical probability.
- Learn random variables and probability distributions.
- Create Venn diagrams.
- Analyse contingency tables.
- Understand relationships between events.
- Apply Bayes' Theorem.

## 📂 Project Files

| File | Description |
|---|---|
| 📓 `Expectation_Decider.ipynb` | Practical implementation with Python codes and outputs |
| 📄 `Expectation_Decider_Theory.pdf` | Handwritten theory notes covering Q1–Q7 |
| 📊 `student_data.csv` | Dataset of 200 students |
| 📘 `README.md` | Project documentation |

## 📊 Dataset Information

The dataset contains 200 student records and the following columns:

| Column | Description |
|---|---|
| `study_hours` | Weekly study hours |
| `attendance` | Attendance percentage |
| `group_discussion` | Yes / No |
| `previous_test_score` | Previous test score |
| `final_exam_pass` | Pass / Fail |

## 📚 Questions & Practical Implementation

### 1️⃣ Q1 – Understanding the Basics

Learned probability definitions, important terms, sample space, outcomes and events.

```python
pass_count = (df["final_exam_pass"] == "Pass").sum()
probability = pass_count / len(df)

print("Probability:", probability)
```

### 2️⃣ Q2 – Types of Probability

Calculated empirical and theoretical probability.

```python
empirical = pass_count / len(df)
theoretical = 1 / 2

print(empirical)
print(theoretical)
```

### 3️⃣ Q3 – Random Variable & Probability Distribution

Calculated the probability distribution, mean and variance for 3 selected students.

```python
p = (df["final_exam_pass"] == "Pass").mean()
n = 3

for x in range(n + 1):
    prob = math.comb(n, x) * p**x * (1-p)**(n-x)
    print(x, round(prob, 4))

mean = n * p
variance = n * p * (1-p)
```

### 4️⃣ Q4 – Venn Diagram

Compared study hours above 10 and attendance above 80%.

```python
from matplotlib_venn import venn2

A = df["study_hours"] > 10
B = df["attendance"] > 80

both = (A & B).sum()

venn2(
    subsets=(A.sum()-both, B.sum()-both, both),
    set_labels=("Study Hours > 10", "Attendance > 80%")
)

plt.show()
```

### 5️⃣ Q5 – Contingency Table

Analysed group discussion and final exam results.

```python
table = pd.crosstab(
    df["group_discussion"],
    df["final_exam_pass"]
)

display(table)
display(table / len(df))
```

### 6️⃣ Q6 – Understanding Relationships

Checked whether events are independent, dependent or mutually exclusive.

```python
A = df["group_discussion"] == "Yes"
B = df["final_exam_pass"] == "Pass"

p_both = (A & B).mean()

if abs(p_both - A.mean()*B.mean()) < 0.000001:
    print("Independent")
else:
    print("Dependent")

print("Mutually Exclusive:", p_both == 0)
```

### 7️⃣ Q7 – Bayes' Theorem

Calculated the probability of passing given high attendance.

```python
p1 = 0.70
p2 = 0.40
p_high = 0.60

p_pass = (p_high - p2) / (p1 - p2)
result = (p1 * p_pass) / p_high

print("Final Probability:", round(result, 4))
```

**Final Result: 77.78%**

## 📹 Project Demo Video

🎬 Watch my complete project walkthrough:

[▶️ Click Here to Watch Project Video] :

https://drive.google.com/file/d/1DpZYnOgc-WHjVvw2tvks7-MDQpgv1h5u/view?usp=sharing

*The video demonstrates the project, Python code, calculations and results.*

## 📄 Theory Documentation

My handwritten theory notes cover all seven questions, including definitions, formulas, explanations and calculations.

📥 **[📄 View / Open Handwritten Theory PDF](./Expectation%20decider%20theory.pdf)**



## 📈 Key Findings

| Analysis | Result |
|---|---:|
| Total Students | 200 |
| Students Passed | 115 |
| Pass Probability | 57.5% |
| Group Discussion (Yes) | 100 |
| Study Hours > 10 | 91 |
| Attendance > 80% | 90 |
| Both Venn Conditions | 34 |
| P(Pass \| Discussion = Yes) | 59% |
| Bayes' Theorem Result | 77.78% |

## 🛠️ Tools & Technologies

- 🐍 Python
- 📓 Jupyter Notebook
- 🐼 Pandas
- 🔢 NumPy
- 📊 Matplotlib
- 🔵 Matplotlib-Venn
- 🧮 Math Library
- 📄 PDF Documentation

## 🎓 Learning Outcomes

- Improved understanding of probability and statistics.
- Practised Python programming.
- Learned data analysis using Pandas and NumPy.
- Understood probability distributions and event relationships.
- Applied mathematical concepts to student data.

## 🏁 Conclusion

📊 Analysed 200 student records.

📚 Completed all 7 probability questions.

🐍 Practised Python programming and data analysis.

📈 Created probability tables and diagrams.

💡 Learned practical applications of Statistics.

**✨ Project Completed Successfully!**

---

## 👩‍💻 Author

**Simran Gohel**

*Mathematics & Advanced Statistics Project*

⭐ Thank you for visiting my project!
