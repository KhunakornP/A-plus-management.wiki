## Coding Style
Use [Black coding style](https://black.readthedocs.io/en/stable/)

## Coding Rules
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

## Code Checking and Formatting Tools
- Use [Ruff](https://docs.astral.sh/ruff/) for code checking and formatting. Configuration file (ruff.toml) will be provided in the project's repository.
  - According to [Ruff documentation](https://docs.astral.sh/ruff/faq/#is-the-ruff-linter-compatible-with-black), Ruff can be use as a drop-in replacement for Black formatter
- Use mypy for static type checking.

## Branch naming convention
See [Branch naming convention](../wiki/Branching%20guidelines)

## Team Charter
See [[Team Charter]]