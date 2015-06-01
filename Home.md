# Welcome to the Parse.py wiki!

You'll find here anything you need.
***

#### Level 0 - First time see Parse.py:
```python
from parse import *

greet = word() + word() + liter("!")
print(greet.parse("Hello world!"))
```

It's simple as Python itself, so you easily get familiar!

#### Level 1 - Let's improve it a bit:
```python
from parse import *

greet = word() + word() + liter("!") + DOC_END    # EOF in case of longer string.
print(greet.parse("Hello world!")[0])             # '[0]' is the "parsed" part of output, second is the rest of string (in this case '')
```