## Coding standard
Use [Black coding style](https://black.readthedocs.io/en/stable/)

## Naming convention
- Use camelCase for function and method names \
- Use snake_case for local variables \
- Use ALL_CAPS for global variables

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

## Code checking tools
- Use [ruff](https://docs.astral.sh/ruff/) for code and PEP257-standard docstring checking
- Use mypy for static type checking

## handling exceptions
Always log exceptions in a log file. \
Write some logic to redirect or handle the exception. Do not just return a message.

## When to raise an exception
Raise an exception when:
- An invalid argument is used
- An object does not exist
- An Error occurs such as a ValueError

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