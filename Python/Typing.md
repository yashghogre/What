
#### @overloads

```python
from typing import Literal, overload

@overload
def transform(data: str, mode: Literal["split"]) -> list[str]:
    ...
    
@overload
def transform(data: str, mode: Literal["upper"]) -> str:
    ...

def transform(data: str, mode: Literal["split", "upper"]) -> list[str] | str:
    if mode == "split":
        return data.split()
    else:
        return data.upper()

split_words = transform("hello world", "split")  # Return type is list[str]
split_words[0]  # Type checker is happy

upper_words = transform("hello world", "upper")  # Return type is str
upper_words.lower()  # Type checker is happy
upper_words.append("!")  # Cannot access attribute "append" for "str"

```
Helps in having multiple strict signatures to a single function. This function will return `list[str]` only if the mode is "split", else if the mode is "upper" it will return `str`

#### Keyword and positional arguments

Arguments after * are all positional arguments and arguments before / are all positional arguments.

```python
#   KW+POS | KW ONLY
#       vv | vv
def foo(a, *, b):
    ...
    
# == ALLOWED ==
foo(a=1, b=2)  # All keyword
foo(1, b=2)  # Half positional, half keyword

# == NOT ALLOWED ==
foo(1, 2)  # Cannot use positional for keyword-only parameter
#      ^
```

```python
# POS ONLY | KW POS
#       vv | vv
def bar(a, /, b):
    ...
    
# == ALLOWED ==
bar(1, 2)  # All positional
bar(1, b=2)  # Half positional, half keyword

# == NOT ALLOWED ==
bar(a=1, b=2)  # Cannot use keyword for positional-only parameter
#   ^
```

#### `__future__.annotations` lifesaver

This helps in forward referencing and makes the code look better.

```python
from __future__ import annotations

class Foo:
	def __init__(self):
		return Foo    # This was not possible without annotations, and we had to use "Foo"
```

#### Generics

Earlier, from python 3.5 to 3.11, we had generics like this:
```python
# OLD SYNTAX - Python 3.5 to 3.11

from typing import Generic, TypeVar

UnBounded = TypeVar("UnBounded")
Bounded = TypeVar("Bounded", bound=int)
Constrained = TypeVar("Constrained", int, float)

class Foo(Generic[UnBounded, Bounded, Constrained]):
    def __init__(self, x: UnBounded, y: Bounded, z: Constrained) -> None:
        self.x = x
        self.y = y
        self.z = z
```

Now, in 3.12 we have:
```python
# NEW SYNTAX - Python 3.12+

class Foo[UnBounded, Bounded: int, Constrained: int | float]:
    def __init__(self, x: UnBounded, y: Bounded, z: Constrained) -> None:
        self.x = x
        self.y = y
        self.z = z
```

#### `__slots__` for class attributes

Using `__slots__` for class attributes can speed up the overall class creation and access process. Normally, python stores the attributes in a hash table like structure called `__dict__`. In Contrast, `__slots__` stores these attributes in array-like structure which gives the overall lookup speed up a minor bump. The values are now accessed in O(1) time.

```python
class Person:
	__slots__ = ('name', 'age')
	
	def __init__(self, name, age):
		self.name = name
		self.age = age
```