#### zmq.proxy(frontend, backend)

#### zmq.monitored_queue(frontend, backend, monitor, in_prefix, out_prefix)
- zmq.Poller 를 이용하여 proxy 구현 및 monitor 기능 수행

#### Device, ThreadDevice, ProcessDevice
- 백그라운드에서 실행되는 ZMQ 디바이스
- 소켓 인스턴스를 전달하는 하지 않고, 소켓 타입을 전달
- 최종적으로 zmq.proxy() 실행

```python
dev = Device(zmq.QUEUE, zmq.DEALER, zmq.ROUTER)
dev.bind_in("tcp://*:5559")
dev.bind_out("tcp://*:5560")
dev.start()
```

#### Proxy, ThreadProxy, ProcessProxy
- Device 에 모니터 소켓을 추가
- 최종적으로 zmq.proxy() 실행

```python
dev = Proxy(zmq.DEALER, zmq.ROUTER, zmq.PUB)  # Proxy(zmq.DEALER, zmq.ROUTER)
dev.bind_in("tcp://*:5559")
dev.bind_out("tcp://*:5560")
dev.bind_on("tcp://*:5561")
dev.start()
```

#### MonitoredQueue, ThreadMonitoredQueue, ProcessMonitoredQueue
- Proxy 에서 모니터에서 사용되는 message prefix 설정 추가 (기본 : 'in', 'out')
- 최종적으로 zmq.monitored_queue 이용


```python
dev = MonitoredQueue(zmq.DEALER, zmq.ROUTER, zmq.PUB, 'in', 'out')  # MonitoredQueue(zmq.DEALER, zmq.ROUTER)
dev.bind_in("tcp://*:5559")
dev.bind_out("tcp://*:5560")
dev.bind_on("tcp://*:5561")
dev.start()
```