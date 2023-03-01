# Crossword representation

## `CrosswordImprovable`

This class can be imported from the platyrynchos package:

```python
>>> from platyrhynchos import CrosswordImprovable

```

It is a subclass of the `Crossword` class, implementing `ColRow` class to retrieve columns and rows and a default size.

### `make` static method for creating new crosswords

To generate the beginner one-word puzzles, you should use the static method `CrosswordImprovable.make`. Consult the docstring for the arguments.

```python
>>> print(CrosswordImprovable.make("dupa", 10, 4))
dupa::::::
::::::::::
::::::::::
::::::::::

>>> print(CrosswordImprovable.make("dupa", 4, 1))
dupa

```

Note how you can also print
