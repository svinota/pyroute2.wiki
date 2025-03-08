IPRoute requirements:

* support threaded environments
* leave no open resources after close()

| socket \ event loop | 1 per object | 1 per thread | 1 per call |
|---------------------|--------------|--------------|------------|
| 1 per object        | — ¹          | — ² ³        | ± ⁵        |
| 1 per thread        | — ¹          | — ²          | ± ⁵        |
| 1 per call          | — ¹ ⁴        | — ⁴          | — ⁴        |

_____________

¹. asyncio event loops can not be shared between threads, this alternative doesn't fit the requirement

². thread-local event loops is ok, but they require an explicit termination, so not compatible with exiting user's code

³. single socket can not be used in multiple event loops other than via `os.dup()`, but it creates a problem of duplicated traffic and its consumption

⁴. disposable sockets for every call require creating either via `socket.socket()` that will be expensive in case of network namespaces, or via `os.dup()`, see comment above

⁵. using one socket in multiple event loops sequentially is technically possible, but not supported by `asyncio` and requires workarounds.