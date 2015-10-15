## 특징
 - 임베디드 네트워킹 라이브러리 (ActiveMQ or RabbitMQ 같은 메시징 브로커가 존재하지 않음)
 - 사용자에 익숙한 Socket Style API로 디자인된 라이브러리
 - 메시지 수신이 가능하지 않을 때는 Queuing 될 수 있다
 - 많은 노력 없이도 복잡한 통신 시스템을 설계할 수 있도록 해주는 메시징 라이브러리
 - 분산 또는 동시성 애플리케이션에서 유용하다
 - 라우팅이 가능한 메일박스다

분산 애플리케이션(Distributed Application)은 거대한 하나의 애플리케이션(Monolithic Application) 보다 변화에 대응하기 쉽다.

## Messaging Pattern
 - Request-Reply Pattern
 - Publish/Subscribe pattern
 - 

## Installation in python
```sh
# pip install pyzmq
```

### 버전 확인
```python
import zmq

print(zmq.pyzmq_version())
```

### ZeroMQ Context
zmq 라이브러리 기능을 사용하기 전에 먼저 생성 되야 한다.
```python
import zmq

context = zmq.Context()
```

### ZeroMQ Sockets
zmq 소켓은 context 를 통해 생성할 수 있다.
```python
socket = context.socket(zmq.REP)
```

## Example

### REQ/REP
![](https://github.com/imatix/zguide/raw/master/images/fig2.png)
#### Replay
메시지 응답
```python
import zmq

context = zmq.Context()
socket = context.socket(zmq.REP)
socket.bind('tcp://127.0.0.1:10101')

while True:
    print('recv : ' + socket.recv_string())
    socket.send_string('world')
```

#### Request
```python
import zmq
import time

context = zmq.Context()
socket = context.socket(zmq.REQ)
socket.connect('tcp://127.0.0.1:10101')

while True:
    socket.send_string('hello')
    print('recv : ' + socket.recv_string())
    time.sleep(3)
```

### Pub/Sub
SUB 의 경우 반드시 setsockopt() 를 사용하여 subscription 을 설정해야 한다.

![](https://github.com/imatix/zguide/raw/master/images/fig4.png)

#### Publisher
3 초에 한번 메시지 전송
```python
import zmq
import time

context = zmq.Context()
socket = context.socket(zmq.PUB)
socket.bind('tcp://127.0.0.1:10100')

while True:
    socket.send_string('Hello')
    time.sleep(3)
```

#### Subscriber
```python
import zmq

context = zmq.Context()
socket = context.socket(zmq.SUB)
socket.connect('tcp://127.0.0.1:10100')
socket.setsockopt_string(zmq.SUBSCRIBE, '') # it will capture all messages

while True:
    print(socket.recv_string())
```


