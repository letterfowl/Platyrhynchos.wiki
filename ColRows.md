# Crossword representation

## `CrosswordImprovable`

This class can be imported from the platyrhynchos package:

```python
>>> from platyrhynchos import CrosswordImprovable
>>> c = CrosswordImprovable({(0,1):'a', (2,1):'b', (4,1):'s', (1,1):'g'}, 10, 10, words_horizontal={'a':{(0,1)}}, crossings = {(0,1)})

```

```python
>>> list(c.colrow(False, 1).yield_regexes())
['^agb.{1}s.{0,5}$', '^.{0,5}$', '^agb.{0,1}$', '^.{0,1}s.{0,5}$']

>>> list(c.colrow(True, 0).yield_regexes())
['^.{0,1}a.{0,8}$', '^.{0,8}$', '^.{0,1}$']

```
