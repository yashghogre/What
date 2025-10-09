
> Below topics were takes from this [blog](https://blog.edward-li.com/tech/advanced-python-features/)
#### For-else statements

If we want to find out if the for loop ends without breaking, we can find this out without introducing a new variable by using the for-else statements.
```python
# ===== Write this instead =====

for server in servers:
    if server.check_availability():
        logger.info(f"Found server: {server}")  # Adding some side-effects here
        primary_server = server
        break
else:
    # Use the backup server if no server was found
    logger.info("No server found. Using backup server.")
    primary_server = backup_server

# Continue execution with whatever server we found
deploy_application(primary_server)
```

#### Walrus operator

To define and check the value all in a single line, we can use the walrus operator.
```python
# ===== Don't write this =====
response = pattern.search(line)
if response:
    print('You pressed:', response)
else:
    print('You pressed nothing')
```

```python
# ===== Write this instead =====
if response := pattern.search(line):
    print('You pressed:', response)
else:
    print('You pressed nothing')
```

#### Advanced f-string string formatting

There exists a hidden formatting syntax called Format mini-language.

Input:
```python
print(f"{' [ Run Status ] ':=^50}")
print(f"[{time:%H:%M:%S}] Training Run {run_id=} status: {progress:.1%}")
print(f"Summary: {total_samples:,} samples processed")
print(f"Accuracy: {accuracy:.4f} | Loss: {loss:#.3g}")
print(f"Memory: {memory / 1e9:+.2f} GB")
```

Output:
```
=================== [ Run Status ] ===================
[11:16:37] Training Run run_id=42 status: 87.4%
Summary: 12,345,678 samples processed
Accuracy: 0.9876 | Loss: 0.0123
Memory: +2.75 GB
```

#### `@cache` for faster function calls

Without `cache`, we need to manually cache the results like so :(
```python
FIB_CACHE = {}

# With Manual Caching :(
def fib(n):
    if n in FIB_CACHE:
        return FIB_CACHE[n]
    if n <= 2:
        return 1
    FIB_CACHE[n] = fib(n - 1) + fib(n - 2)
    return FIB_CACHE[n]
```

with `@cache`, the code is reduced to:
```python
from functools import cache

# Same code with new Python 3.9's cache :D
@cache
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

For excessive control over cache size, we can use `@lru_cache`, that is an older decorator.
```python
from functools import lru_cache

# Same code with lru_cache :)
@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

`@cache` is newer decorator, unless we need to explicitly mention the cache size, use this instead of `@lru_cache` :)

