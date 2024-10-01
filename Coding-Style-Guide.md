## Coding Standard
Use [Black coding style](https://black.readthedocs.io/en/stable/)

## Naming Convention
Use [PEP8 naming convention](https://peps.python.org/pep-0008/)

## Docstrings
Use ISP's special sphinx-style docstring and ensure that it's PEP257-compliant
```
def average(values: Collection[float|int]) -> float:
    """Compute the arithmetic average of a collection of values.

    :param values: non-empty collection of numeric values to average
    :returns: the population average of the values
    :raises ValueError: if collection is empty or contains invalid values
    """
```

## When to raise an exception
Raise an exception when:
- An invalid argument is used
- An object does not exist
- An Error occurs such as a ValueError
### Handling Exceptions
Always log exceptions in a log file.
Write some logic to redirect or handle the exception. Do not just return a message.

## If statements
In general try to check using guard clauses instead of multiple nested if statements
for example: 
```
# the following is psuedo code
def Add_task(task):
    If task is not valid:
        raise SomeException
    If User is not Authenticated
        redirect user to login and comeback later
    # business logic
    return
```

## Code Checking Tools
- Use [Ruff](https://docs.astral.sh/ruff/) for code checking and formatting. Configuration file (ruff.toml) will be provided in the project's repository.
- Use mypy for static type checking.