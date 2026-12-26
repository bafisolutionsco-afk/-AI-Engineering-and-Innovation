# AI Learning — Session 01
**Date:** Saturday, 26 December 2026  
**Time:** 17:00–18:00 (60 minutes)  
**Track:** AI Engineering foundation — CS50P, Lecture 0: Functions  
**Working environment:** Windows + VS Code + Python 3.13  
**Business context:** Customer Credit Risk Prediction

## Session objective
By the end of this session, you should be able to:
1. Explain why a block of code is placed inside a function.
2. Define a Python function using `def`.
3. pass an input (parameter) to a function.
4. return a calculated result and use it elsewhere in the program.
5. distinguish `return` from `print`.

We will not introduce libraries, machine learning, or new setup today.

## Recommended video — watch this segment
**Official CS50P Lecture 0 — Functions, Variables (CS50 / David J. Malan):**  
https://www.youtube.com/watch?v=JP7ITIXGpHk

Watch only **01:26:14–01:50:24** today (about 24 minutes). This is the section on defining functions, scope and return values. Do not try to finish the full lecture today. If the English explanation becomes difficult, use the course transcript or ask for a Persian explanation after watching a short segment.

Official course page and free OpenCourseWare: https://cs50.harvard.edu/python/

## 60-minute plan

### 1) Video and notes — 25 minutes
- Watch 01:26:14–01:50:24.
- Pause when the instructor introduces `def`, parameters, scope, or `return`.
- Write down only these four terms:
  - function
  - parameter
  - return value
  - scope
- Do not copy every line from the lecture.

### 2) Guided explanation — 10 minutes
Use this business example:

```python
def calculate_debt(purchase, payment):
    debt = purchase - payment
    return debt
```

Meaning:
- `def` starts a function definition.
- `calculate_debt` is the function's name.
- `purchase` and `payment` are parameters: inputs the function receives.
- `debt` is calculated inside the function.
- `return debt` sends the result back to the line that called the function.

Important distinction:
- `print(...)` displays something on the screen.
- `return ...` gives a result back to the rest of the program so it can be reused.

### 3) Build — 20 minutes
Create a new file in the existing `AI_Learning` folder:
`session_01_functions.py`

Type and run this code:

```python
def calculate_debt(purchase, payment):
    debt = purchase - payment
    return debt


customers = [
    {"name": "A", "purchase": 500, "payment": 350},
    {"name": "B", "purchase": 300, "payment": 300},
    {"name": "C", "purchase": 800, "payment": 500}
]

for customer in customers:
    debt = calculate_debt(customer["purchase"], customer["payment"])
    print(customer["name"], "Debt:", debt)
```

Expected output:

```text
A Debt: 150
B Debt: 0
C Debt: 300
```

Then make one small change yourself: add customer D with purchase 650 and payment 400. Run the program and check the result.

### 4) Explain and record — 5 minutes
Without looking at the code, explain in your own words:
- What does the function receive?
- What does it return?
- Why is it better to write the debt calculation once in a function rather than repeat it for every customer?

## Scope boundary for today
Do not add risk categories, weights, machine learning, pandas, APIs, or databases today. We are strengthening the programming foundation before building a model.

## Three-pillar connection
- **AI Engineering (today's main build):** reusable function and data flow.
- **AI Technology:** understand that larger AI systems are assembled from smaller components; functions are one basic building block, not an AI model by themselves.
- **AI Innovation:** note one future product question: could a repeatable credit-risk assessment process create measurable value for a distributor? Do not design or sell a product yet; this is only a hypothesis to test later.

## Completion evidence
At the end, keep:
1. `session_01_functions.py`
2. A short Persian explanation of function, parameter and return.
3. Any error message you encountered and how you resolved it.

If the video takes longer or the concept is not clear, stop and continue next session. Understanding is more important than finishing the page.
