# Python Learning Log — 29 December 2026

## Session focus
Python fundamentals: function parameters and arguments, calling a reusable function with different inputs, multiple parameters, and String vs Integer.

## What was learned and demonstrated

### 1. One parameter
The learner independently wrote:

```python
def show_age(age):
    print(age)

show_age(41)
show_age(30)
```

Key understanding:
- `age` in the function definition is a parameter.
- `41` and `30` in the calls are arguments.
- One function definition can be called many times with different arguments.
- The function does not need to be redefined for each person/value.

### 2. More than one parameter
The learner independently wrote:

```python
def show_age(name, age):
    print(name, age)

def show_employee(name, age, salary):
    print(name, age, salary)
```

The learner understood that the number and order of arguments must match the parameters. After feedback about string literals, the calls were corrected to:

```python
show_employee("Sajad", 41, 5000)
show_employee("Ali", 30, 3500)
```

### 3. String vs Integer
We separated Dictionary Key/Value from Python data types:
- A Dictionary key is a role within a dictionary structure.
- Quotes mark a string literal; they do not mean “key”.
- `41` is an integer; `"41"` is a string.
- `+` adds two numbers, concatenates two strings, and does not directly combine a string and an integer.

The learner correctly predicted all three outcomes:
- `10 + 20` → `30`
- `"10" + "20"` → `"1020"`
- `10 + "20"` → TypeError

## Evidence-based status

| Skill | Status | Evidence |
|---|---|---|
| Define a function with one parameter | Demonstrated | Independently wrote `show_age(age)` |
| Distinguish parameter and argument | Demonstrated in basic examples | Correctly identified definition vs call values |
| Reuse one function with different inputs | Demonstrated | Multiple calls with different ages |
| Define a function with multiple parameters | Practiced | Independently wrote `show_employee(name, age, salary)` |
| Call a multi-parameter function | Practiced with correction | Corrected string arguments by adding quotes |
| Distinguish String and Integer | Demonstrated in basic examples | Three correct output predictions |
| Distinguish Dictionary Key/Value from data types | Needs review | Initial conceptual mix-up corrected through explanation |
| Explain `print` vs `return` | Not started in this session | Next learning topic |

## What should not be claimed yet
- Do not mark the entire Function topic as mastered.
- Do not claim full mastery of Python data types or type conversion.
- Do not mark `print` vs `return` as learned.
- Do not move to advanced function concepts before the current foundations are consolidated.

## Next session — continue from here
1. Brief retrieval review: parameter vs argument; one function called multiple times.
2. Brief distinction: Dictionary Key/Value vs String/Integer.
3. Introduce `return` only after a short conceptual explanation, then compare it with `print` using one very small example.
4. Give one independent exercise; do not combine Dictionary, Tuple, and multiple new concepts in the same exercise.

## Teaching approach that worked
- One concept at a time.
- Explain the purpose and meaning of each syntax element before asking for code.
- Let the learner write the code independently.
- Correct the smallest error without replacing the learner's whole solution.
- Check understanding with prediction questions before introducing the next concept.

**Session outcome:** Clear foundational progress. The learner reported that the step-by-step approach is helping them understand Python from the ground up. Continue at this pace rather than accelerating into compound exercises.
