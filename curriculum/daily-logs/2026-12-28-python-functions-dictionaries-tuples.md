# AI Daily Learning Log — 2026-12-28
## Session
**Topic:** Python functions, dictionaries, return values, tuples, and tuple unpacking  
**Planned duration:** approximately 60 minutes  
**Session outcome:** Core function + dictionary pattern was applied successfully in two fresh exercises. Multiple return values and tuple unpacking remain in progress. The session was stopped early because the learner was feeling unwell; no pressure to continue tonight.

## Concepts reviewed
- Dictionary structure: `{"key": value}`, with commas between entries and colons between key and value.
- Dictionary access: `customer["purchase"]`.
- Python is case-sensitive: `"purchase"` and `"Purchase"` are different keys; the latter raises `KeyError` if it is not present.
- Function definition with `def`, parameters, arguments, local calculation, and `return`.
- `return` passes a value back to the caller; `print` displays a value.
- Calling a function using values retrieved from a dictionary.
- Multiple values after `return` are returned together as a tuple.
- Tuple unpacking assigns tuple elements, in order, to separate variables.
- Function body indentation versus statements outside the function.
- Scope: local variables defined inside a function are not automatically available outside it.

## Successful learner work
### 1. Debt calculation
The learner independently produced the correct logic and structure:
```python
def calculate_debt(purchase, payment):
    debt = purchase - payment
    return debt

customer = {"name": "ali", "purchase": 1200, "payment": 850}
result = calculate_debt(customer["purchase"], customer["payment"])
print(customer["name"], "debt:", result)
```
Expected output: `ali debt: 350`.

### 2. Final product price
The learner independently solved a new function + dictionary problem:
```python
def calculate_finalprice(price, discount):
    finalprice = price - discount
    return finalprice

product = {"name": "laptop", "price": 800, "discount": 100}
result = calculate_finalprice(product["price"], product["discount"])
print(product["name"], "finalprice", result)
```
Expected output: `laptop finalprice 700`.

## Errors and learning gaps observed
- Missing `=` in dictionary assignment.
- Confusing commas and colons in dictionary entries.
- Writing a key/value pair as one string rather than separate key and value.
- Typing a function name differently from its definition.
- Case mismatch in dictionary keys causes `KeyError`.
- Incorrect indentation placed a function call inside the function body, which would cause recursive calls.
- Referencing function-local names outside the function instead of unpacking returned values.
- The salary exercise returned only the total, while the task required three returned values.
- Tuple unpacking was understood with guidance, but has not yet been completed independently in a fresh exercise.

## Current mastery status
- Function definition, parameters, arguments, return, print: **Verified for basic single-return use**.
- Dictionary creation and key access: **Practiced; continue verification with mutation/iteration and more independent cases**.
- Combining function + dictionary: **Verified in two fresh calculation exercises**.
- Multiple return values / tuple: **In progress**.
- Tuple unpacking: **In progress**.
- Scope and indentation: **Needs review / more independent practice**.

## Next session — resume here, do not restart from zero
1. Brief retrieval quiz: explain `return` vs `print`, and why `customer["purchase"]` differs from `customer["Purchase"]`.
2. Rebuild a function that returns three values: base salary, bonus, and total salary.
3. Call it outside the function body.
4. Unpack the tuple into three variables and print each value.
5. Explain why `base_salary` and `bonus` inside the function cannot simply be printed outside it unless returned or otherwise defined there.
6. Include one deliberate indentation or key-name error and diagnose it from the error message.

**Instruction for next session:** Keep the pace small and supportive. Do not introduce a new topic until tuple return, unpacking, and scope are independently demonstrated. The learner ended the session unwell; resume fresh, without treating this as lost progress.
