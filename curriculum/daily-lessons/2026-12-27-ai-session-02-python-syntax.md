# AI Learning — Session 02
**Date:** Sunday, 27 December 2026  
**Duration:** 60 minutes  
**Track:** AI Engineering foundation — Python syntax and code reading  
**Environment:** Windows + VS Code + Python 3.13  
**Context:** Customer Credit Risk Prediction

## Why this session comes next
The previous session introduced function definitions, parameters, arguments, function calls, and return values. Before adding more programming concepts, this session strengthens the visual grammar of Python: what parentheses, brackets, braces, quotes, commas, colons, indentation, and underscores mean.

The goal is not to memorize punctuation names. The goal is to read a short Python program and understand how its structure is expressed.

## Learning outcomes
By the end, the learner should be able to:
1. Distinguish () from [] and {}.
2. Explain why strings use quotation marks.
3. Identify the role of commas and colons in the examples below.
4. Explain why indentation matters in Python.
5. Distinguish = from ==.
6. Read a small function that receives values from a dictionary and returns a result.

## Part 1 — The visual grammar of Python

### 1. Parentheses ()
Common uses in this lesson:
- Define the input area of a function: **def calculate_debt(purchase, payment):**
- Call a function and pass arguments: **calculate_debt(500, 350)**
- Group an expression when needed: **(purchase - payment)**

Think: parentheses often group inputs or an expression.

### 2. Square brackets []
Used to create a list or access an item by position/key.
- List: **customers = ["A", "B", "C"]**
- Dictionary lookup: **customer["purchase"]**

Think: square brackets mean “a collection item” or “get the value associated with this key,” depending on context.

### 3. Curly braces {}
Used to create a dictionary: a structure that stores key–value pairs.
**customer = {"name": "A", "purchase": 500, "payment": 350}**

Here:
- **"name"** is a key and **"A"** is its value.
- **"purchase"** is a key and **500** is its value.

### 4. Quotation marks " " or ' '
They mark text (a string).
- **"A"** is text.
- **500** is a number.
- **"500"** is text, not the number 500.

Use matching opening and closing quotation marks. In this course, use double quotes consistently for examples unless there is a reason not to.

### 5. Comma ,
Separates items:
- Parameters: **purchase, payment**
- Arguments: **500, 350**
- Dictionary entries: **"name": "A", "purchase": 500**

A comma separates; it does not mean “and” in the same way as ordinary prose.

### 6. Colon :
Introduces a block after statements such as a function definition, if, for, and while.
**def calculate_debt(purchase, payment):**

The indented lines below belong to that function.

### 7. Indentation
Python uses indentation (spaces at the start of a line) to show which instructions belong together. It is not decoration.
Use four spaces for each indentation level. VS Code usually helps maintain this automatically.

### 8. Underscore _
Used in readable Python names:
- **calculate_debt**
- **customer_name**

It is called an underscore, not an underline. It is part of the name. Python variable and function names cannot contain spaces or hyphens.

### 9. Assignment = versus comparison ==
- **debt = purchase - payment** assigns a value to a variable.
- **debt == 0** checks whether two values are equal.

Do not confuse “store this value” with “check whether these values are equal.”

### 10. Comment marker #
Anything after # on that line is a comment for the reader; Python does not execute it as code.
**# Calculate the customer's outstanding debt**

## Part 2 — Read this program carefully

~~~python
def calculate_debt(purchase, payment):
    debt = purchase - payment
    return debt


customer = {
    "name": "A",
    "purchase": 500,
    "payment": 350
}

result = calculate_debt(customer["purchase"], customer["payment"])

print(customer["name"], "Debt:", result)
~~~

Expected output:

~~~text
A Debt: 150
~~~

### Read it in layers
1. The function is defined with two parameters: **purchase** and **payment**.
2. The function calculates **debt** and returns it.
3. The dictionary stores one customer's information as key–value pairs.
4. **customer["purchase"]** retrieves the purchase value from the dictionary.
5. **customer["payment"]** retrieves the payment value.
6. Those two retrieved values are passed as arguments to the function.
7. The returned result is stored in **result**.
8. **print** displays the customer's name and the calculated debt.

## Part 3 — 60-minute study plan

| Time | Activity |
|---:|---|
| 0–8 min | Retrieval: explain function, parameter, argument, call, and return without looking at the previous note. |
| 8–23 min | Study the punctuation and structure guide above; point to each symbol in the example. |
| 23–43 min | Type the program into **session_02_python_syntax.py**, save it, and run it in VS Code. |
| 43–53 min | Make the independent changes below and run the program again. |
| 53–60 min | Explain the program in your own words and record one question or error. |

## Part 4 — Independent changes
Do these one at a time:
1. Change purchase from **500** to **700**. Predict the result before running.
2. Change payment from **350** to **450**. Predict the result before running.
3. Change the customer's name from **"A"** to **"Customer A"**.
4. Add a comment above the function explaining its purpose.
5. Identify every pair of parentheses, square brackets, braces, quotation marks, comma, and colon in the program and explain its role.

Do not add loops, conditions, classes, libraries, or machine learning in this session.

## Quick understanding check
Answer in your own words:
1. Why is **"purchase"** in quotation marks but **500** is not?
2. What is the difference between **customer["purchase"]** and **calculate_debt(...)**?
3. What would likely happen if the colon after the function definition were removed?
4. Why must the two lines inside the function be indented?
5. What is the difference between **=** and **==**?

## Mastery evidence
No new checklist item is marked complete just because this note has been read. Evidence requires the learner to explain the symbols, predict outputs before execution, make changes independently, and identify/fix a simple syntax or logic error.

## Review plan
- Next study session: begin with a 5–8 minute closed-note retrieval of today's symbols and the previous function concepts.
- 24-hour review: recreate the example from memory, then compare it with the note.
- Weekly review: explain the difference between function inputs, dictionary keys, and returned values using a new customer example.

## Carry-forward
If any symbol or line remains unclear, continue this lesson rather than adding a new concept. Understanding the structure is more important than finishing the page.


## Session 02 — actual learning record (27 Dec 2026)

### Concepts practised
- Read a dictionary as a variable holding key–value pairs.
- Distinguished dictionary keys (for example, "purchase") from their values (for example, 500).
- Retrieved values using `customer["purchase"]`, `customer["payment"]`, and `customer["name"]`.
- Distinguished numeric values such as `500` from text such as `"500"`.
- Used dictionary values as arguments to a function instead of hard-coding the numbers again.
- Traced the flow: dictionary lookup → function arguments → calculation → returned value → assignment to `result` → display with `print`.
- Identified a missing comma between dictionary entries and a key-name mismatch.
- Practised case sensitivity: `"purchase"` and `"Purchase"` are different keys; the latter raises `KeyError` when only the lowercase key exists.
- Revisited the distinction between `print` (display) and `return` (send a value back to the caller).

### Evidence-based status after the session
- Dictionary key/value and lookup: **in progress**. The learner explained the roles and retrieved known keys correctly; a fresh independent dictionary task and an edit/debug task are still needed.
- Function + dictionary data flow: **in progress**. The learner correctly explained that stored values are retrieved and passed as arguments; independent construction is still pending.
- `print` vs `return`: **in progress / needs reinforcement**. The learner understood that `print` displays a value and that `return` supplies the function result, but initially confused the returned variable name and has not yet completed the final independent output-tracing task.
- Case sensitivity: **introduced and correctly identified** in the guided example; independent transfer remains to be tested.
- Syntax debugging: **partial evidence**. The learner's code contained a missing comma and inconsistent key spelling; we diagnosed and corrected them together, so independent debugging is not yet demonstrated.

### Next-session retrieval (5–8 minutes)
Without opening this note:
1. Explain the difference between a dictionary key and its value.
2. Write the expression that retrieves a customer's payment.
3. Explain the data flow from `customer["purchase"]` into a function call.
4. Predict what a function call assigns to a variable when the function uses `print` but has no `return`.
5. Explain why `customer["Purchase"]` differs from `customer["purchase"]`.

Do not mark these skills complete until the learner can explain, apply in a new example, and inspect/correct an error independently.
