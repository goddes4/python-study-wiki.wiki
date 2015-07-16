# Base Event Loop

## Run an event loop
* BaseEventLoop.run_forever() : Run until stop() is called.
* BaseEventLoop.run_until_complete(coro_or_future) : Run until the Future is done. If the argument is a coroutine object, it is wrapped by async().
* BaseEventLoop.stop() : Stop running the event loop.
* BaseEventLoop.close() : Close the event loop. The loop must not be running.

## Calls
* BaseEventLoop.call_soon(callback, *args)
* BaseEventLoop.call_soon_threadsafe(callback, *args)
```
* callback 에 keyword parameter 를 전달하고자 할 때 functools.partial() 을 사용한다.
  loop.call_soon(partial(callback, param1=value1, param2=value2))
  loop.call_soon(lambda: callback(param1=value1, param2=value2))
* handle 을 return 하며 이를 이용하여 해당 callback 을 취소할 수 있다.
* event loop 와 다른 쓰레드에서 callback 을 등록 하고자 할 경우네는 call_soon_threadsafe 를 이용해야 한다.
```

## Delayed calls
* BaseEventLoop.call_later(delay, callback, *args)
* BaseEventLoop.call_at(when, callback, *args)
* BaseEventLoop.time()

## Creating connections
* 

## Tasks 
* BaseEventLoop.create_task(coro)
```
task = event_loop.create_task(coro)
task.add_done_callback(lambda future: print(future)))
```

***

# Event loops

## Event loop functions
* asyncio.get_event_loop()
* asyncio.set_event_loop(loop)
* asyncio.new_event_loop()

***

# Tasks and coroutines

## Coroutine
* 특정 규칙을 따르는 generator이다.
* @asyncio.corutine이 데코레이팅 되어 있다.
* yield from syntax를 사용한다.
* coroutine은 2가지 의미로 사용된다.
  * coroutine function : @asyncio.coroutine이 데코레이팅된 함수
  * coroutine object : coroutine function을 호출해서 획든된 오브젝트
* coroutine 내부에서 할 수 있는 것
  * `result = yield from future` : future가 완료될 때 까지 기다림
  * `result = yield from coroutine` : 다른 coroutine이 결과를 생산할 때 까지 기다림. coroutine expressions은 다른 coroutine 에서 호출되어야 한다.
  * `return expression` : yield from 을 사용해서 기다리고 있는 coroutine에게 결과를 반환한다.
  * `raise exception` : yield from 을 사용해서 기다리고 있는 coroutine에게 예외를 반환한다.
* coroutine function은 호출하는 것으로 코드가 실행되지 않고 coroutine object가 반환 된다.
* connection object 실행 방법
  * 다른 coroutine에서 yield from coroutine 호출을 통해
  * async() 또는 BaseEventLoop.create_task() 를 통해 
* coroutine은 오직 event loop 가 running 상태일 때 실행된다.

### example : hello world coroutine
```python
import asyncio

@asyncio.coroutine
def hello_world():
    print("Hello World!")

loop = asyncio.get_event_loop()
# Blocking call which returns when the hello_world() coroutine is done
loop.run_until_complete(hello_world())
loop.close()
```

### example : coroutine displaying the current date
```python
import asyncio
import datetime

@asyncio.coroutine
def display_date(loop):
    end_time = loop.time() + 5.0
    while True:
        print(datetime.datetime.now())
        if (loop.time() + 1.0) >= end_time:
            break
        yield from asyncio.sleep(1)

loop = asyncio.get_event_loop()
# Blocking call which returns when the display_date() coroutine is done
loop.run_until_complete(display_date(loop))
loop.close()
```

### example : chain coroutines
```python
import asyncio

@asyncio.coroutine
def compute(x, y):
    print("Compute %s + %s ..." % (x, y))
    yield from asyncio.sleep(1.0)
    return x + y

@asyncio.coroutine
def print_sum(x, y):
    result = yield from compute(x, y)
    print("%s + %s = %s" % (x, y, result))

loop = asyncio.get_event_loop()
loop.run_until_complete(print_sum(1, 2))
loop.close()
```
![](https://docs.python.org/3.4/_images/tulip_coro.png)

## Future (not thread safe)
* cancel() : Cancel the future and schedule callbacks.
* result() : Return the result this future represents.
* exception() : Return the exception that was set on this future.
* add_done_callback(fn) : Add a callback to be run when the future becomes done.
* set_result(result) : Mark the future done and set its result.
* set_exception(exception) : Mark the future done and set an exception.

###  example : future with run_until_complete()
The `run_until_complete()` method uses internally the `add_done_callback()` method to be notified when the future is done.
```python
import asyncio

@asyncio.coroutine
def slow_operation(future):
    yield from asyncio.sleep(1)
    future.set_result('Future is done!')

loop = asyncio.get_event_loop()
future = asyncio.Future()
asyncio.ensure_future(slow_operation(future))
loop.run_until_complete(future)
print(future.result())
loop.close()
```

### example : future with run_forever()
```python
import asyncio

@asyncio.coroutine
def slow_operation(future):
    yield from asyncio.sleep(1)
    future.set_result('Future is done!')

def got_result(future):
    print(future.result())
    loop.stop()

loop = asyncio.get_event_loop()
future = asyncio.Future()
asyncio.ensure_future(slow_operation(future))
future.add_done_callback(got_result)
try:
    loop.run_forever()
finally:
    loop.close()
```

## Task (not thread safe)
Future 의 서브 클래스로서, event loop에서 coroutine object 의 실행 책임을 진다.
* event loop 는 한번에 하나의 task 만 실행이 가능하다.
* task 를 병렬로 실행하려면 다른 쓰레드에서 다른 event loop 로 task 를 실행해야 한다.
* task가 future가 완료를 기다리는 동안 event loop 는 새로운 task 를 실행한다.
* task 인스턴스를 직접 생성하지 말고, `async()` 또는 `BaseEventLoop.create_task()` 를 이용한다.

### example : parallel execution of tasks
```python
import asyncio

@asyncio.coroutine
def factorial(name, number):
    f = 1
    for i in range(2, number+1):
        print("Task %s: Compute factorial(%s)..." % (name, i))
        yield from asyncio.sleep(1)
        f *= i
    print("Task %s: factorial(%s) = %s" % (name, number, f))

loop = asyncio.get_event_loop()
tasks = [
    asyncio.ensure_future(factorial("A", 2)),
    asyncio.ensure_future(factorial("B", 3)),
    asyncio.ensure_future(factorial("C", 4))]
loop.run_until_complete(asyncio.wait(tasks))
loop.close()
```
## Task functions
* asyncio.ensure_future(coro_or_future, *, loop=None)
* asyncio.async(coro_or_future, *, loop=None)
* asyncio.wait(futures, *, loop=None, timeout=None, return_when=ALL_COMPLETED)
* asyncio.wait_for(fut, timeout, *, loop=None)

***

# Transports and protocols (low-level API)

## Transports
* 

## Protocols
* 

## Protocol examples
### TCP echo client protocol
```python
import asyncio

class EchoClientProtocol(asyncio.Protocol):
    def __init__(self, message, loop):
        self.message = message
        self.loop = loop

    def connection_made(self, transport):
        transport.write(self.message.encode())
        print('Data sent: {!r}'.format(self.message))

    def data_received(self, data):
        print('Data received: {!r}'.format(data.decode()))

    def connection_lost(self, exc):
        print('The server closed the connection')
        print('Stop the event lop')
        self.loop.stop()

loop = asyncio.get_event_loop()
message = 'Hello World!'
coro = loop.create_connection(lambda: EchoClientProtocol(message, loop),
                              '127.0.0.1', 8888)
loop.run_until_complete(coro)
loop.run_forever()
loop.close()
```

***

# Stream (high-level API)

## Stream functions
*

## StreamReader

## StreamWriter

## Stream examples
### TCP echo client using streams
```python
import asyncio

@asyncio.coroutine
def tcp_echo_client(message, loop):
    reader, writer = yield from asyncio.open_connection('127.0.0.1', 8888,
                                                        loop=loop)

    print('Send: %r' % message)
    writer.write(message.encode())

    data = yield from reader.read(100)
    print('Received: %r' % data.decode())

    print('Close the socket')
    writer.close()

message = 'Hello World!'
loop = asyncio.get_event_loop()
loop.run_until_complete(tcp_echo_client(message, loop))
loop.close()
```

***

# Subprocess

***

# Synchronization primitives

***

# Queues

***

# Develop with asyncio

## Debug mode of asyncio
* Detect coroutine objects never scheduled
  * coroutine function가 호출되고 그 결과 즉, coroutine object 가 async() 또는 BaseEventLoop.create_task() 에 전달되지 않으면 해달 coroutine object은 실행되지 않는다. 
  * 조건 : environment variable 에 PYTHONASYNCIODEBUG 를 1 로 설정
* Pending task destroyed
  * event loop 에 스케쥴 되기 위해 등록된 coroutine object 가 수행되기 전게 event loop 가 종료되면 에러 로그 출력
  * 조건 : event_loop.set_debug(True)
* Close transports and event loops
  * close()가 호출되지 않을 경우 ResourceWarning 출력
  * 조건 : command line 에 -Wdefault 추가