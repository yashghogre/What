
- **Pipes** or **stdin/stdout** for simple/linear communication
- **sockets** for flexible, bicommunication communication
- **shared memory** for high-performance, low-latency communication
- **message queues** for asynchronous communication
- **RPC** for structured/remote communication

### Pipes

**Pipes** are simple and I am trying to work with them. Maybe writing shell programs can help in easier transmission. Can also make anonymous and FIFO pipes.
```bash
echo "Hello from Program 1" | ./program2
```

```python
# program2.py
import sys
data = sys.stdin.read()
print(f"Received: {data}")
```

**Named Pipe**
```bash
mkfifo mypipe
```
```bash
echo "Hello from Program 1" > mypipe
```
```bash
cat mypipe
```

### Shared Memory

For reduced latency, **shared memory** looks good.
Shared memory allows multiple processes to access the same region of memory.

writer
```python
import posix_ipc

memory = posix_ipc.SharedMemory("/myshm", flags=posix_ipc.O_CREAT, size=1024)
memory.write(b"Hello from Program 1")
```

reader
```python
import posix_ipc

memory = posix_ipc.SharedMemory("/myshm")
data = memory.read()
print(f"Received: {data.decode()}")
memory.close_fd()
```

This above thing works in Linux, they have a different thing in windows called CreateFileMapping and MapViewOfFile APIs in C/C++ or libraries in other languages.