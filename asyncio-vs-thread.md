다수의 concurrent task 가 존재할 때 thread 와 asyncio 의 성능 테스트

task 800개 일 때 결과
thread : 5.202
asyncio : 5.079

### example : thread
```python
import asyncio
from concurrent.futures.thread import ThreadPoolExecutor
from logging import DEBUG
import random
import threading
import datetime
import logging
import time

MAX_TASKS = 800


def long_time_process(task_id):
    """
    예를 들면 외부 open_api 를 이용하여 데이터 수집
    :param task_id:
    :return:
    """
    print(datetime.datetime.now(), threading.current_thread(), "long_time_process start.", task_id)
    # time.sleep(random.randint(1, 5))
    time.sleep(5)
    return "done"


def slow_task(task_id):
    ret = long_time_process(task_id)
    print(datetime.datetime.now(), threading.current_thread(), "slow_task-", task_id, "ret=", ret)


if __name__ == '__main__':

    start_time = time.time()
    with ThreadPoolExecutor(max_workers=MAX_TASKS) as executor:
        for i in range(MAX_TASKS):
            # task 실행
            executor.submit(slow_task, task_id=i)
    process_time = time.time() - start_time

    print("process time : {}".format(process_time))
```

### example : asyncio
```python
import asyncio
from logging import DEBUG
import threading
import datetime
import logging
import time

MAX_TASKS = 800


@asyncio.coroutine
def long_time_process(task_id):
    """
    예를 들면 외부 open_api 를 이용하여 데이터 수집
    :param task_id:
    :return:
    """
    print(datetime.datetime.now(), threading.current_thread(), "long_time_process start.", task_id)
    # yield from asyncio.sleep(random.randint(1, 5))
    yield from asyncio.sleep(5)
    return "done"


@asyncio.coroutine
def slow_task(task_id):
    ret = yield from long_time_process(task_id)
    print(datetime.datetime.now(), threading.current_thread(), "slow_task-", task_id, "ret=", ret)


logging.basicConfig(level=DEBUG)

if __name__ == '__main__':
    event_loop = asyncio.get_event_loop()
    # event_loop.set_debug(True)

    futures = []

    start_time = time.time()
    for i in range(MAX_TASKS):
        # task 등록 : coroutine function 만 등록 가능 (coroutine decorating)
        f = event_loop.create_task(slow_task(task_id=i))
        futures.append(f)

    # 최대 5초간 등록된 task 의 종료를 기다린다.
    event_loop.run_until_complete(asyncio.wait(futures, timeout=5))
    event_loop.close()

    process_time = time.time() - start_time

    print("process time : {}".format(process_time))
```