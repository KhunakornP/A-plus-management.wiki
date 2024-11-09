## Python
### Coding Style
Use [Black coding style](https://black.readthedocs.io/en/stable/)

### Naming Convention
Use [PEP8 naming convention](https://peps.python.org/pep-0008/)

### When to raise an exception
Raise an exception when:
- An invalid argument is used
- An object does not exist
- An Error occurs such as a ValueError
### Handling Exceptions
Always log exceptions in a log file.
Write some logic to redirect or handle the exception. Do not just return a message.

### If statements
In general, try to check using guard clauses instead of multiple nested if statements
for example: 
```
# the following is pseudo code
def Add_task(task):
    If the task is not valid:
        raise SomeException
    If the User is not Authenticated
        redirect the user to login and comeback later
    # business logic
    return
```

### Docstrings
Use ISP's special sphinx-style docstring
```
def average(values: Collection[float|int]) -> float:
    """Compute the arithmetic average of a collection of values.

    :param values: non-empty collection of numeric values to average
    :returns: the population average of the values
    :raises ValueError: if collection is empty or contains invalid values
    """
```
### Type hints
Use collections.abc instead of typing

### Code Checking and Formatting Tools
- Use [Ruff](https://docs.astral.sh/ruff/) for code checking and formatting. Configuration file (ruff.toml) will be provided in the project's repository.
  - According to [Ruff documentation](https://docs.astral.sh/ruff/faq/#is-the-ruff-linter-compatible-with-black), Ruff can be use as a drop-in replacement for Black formatter
- Use mypy for static type checking.

## JavaScript
### Naming conventions
- Use Camel case in Variable and Function declaration.
  ``` js
  const myVariable = 0;

  function myFunction() {
    // do something
  }
  ```
- Use all UPPERCASE for CONSTANT (variable with fixed value, not every variable declared with const).
  ``` js
  const SCORE_WEIGHT = 0.60;
  ```
- Use Pascal case in Class name declaration.
  ``` js
  class MyClass {
    constructor(parameter){
      this.parameter = parameter;
    }
  }
  ```


### Variable declarations
Use `let` and `const` keywords, not `var`.

### Conditional statements
If the `if` statement ends with a `return`, **DO NOT** add an `else` statement.
``` js
if (myVariable > 0) {
  return 'positive';
return 'non-positive';
}
```
Format for conditional statements :
``` js
if (condition) {
  // do something
} else {
  // do something
}
```

### String
Use single quotes for string literals. Don't overuse template literals. If there are no substitutions, **USE** normal string literals.
``` js
// correct
const hugeNumber = 100000001;
const myString = 'Hello world';
console.log(`number equal to ${hugeNumber}`);
```
``` js
// wrong
const myString = "Hello world";
console.log(`number equal to 100000001`); // use string literals instead
```

### Description
Description is not needed but if you want to write one, use JSDoc.
``` js
/**
 * Calculates the sum of two numbers.
 * @param {number} a The first number.
 * @param {number} b The second number.
 * @returns {number} The sum of the two numbers.
 */
function add(a, b) {
    return a + b;
}
```
more information can be found [here](https://jsdoc.app/)

### Equality Operator
Use strict equality ( `===` ) and strict inequality ( `!==` ) instead of normal equality ( `==` ) and inequality ( `!=` ).

### Code Checking and Formatting Tools
Use Prettier for code formatting, and ESLint for code checking.
- Check whether files required formatting.

  ```
  npx prettier . --check
  ```
- Format all files.

  ```
  npx prettier . --write
  ```
- Lint all files.

  ```
  npx eslint .
  ```

- Lint and fix all issues that are automatically fixable.

  ```
  npx eslint . --fix
  ```

## Branch naming convention
See [Branch naming convention](../wiki/Branching%20guidelines)

## Team Charter
See [[Team Charter]]