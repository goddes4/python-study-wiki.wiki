### Install the server (Ubuntu)
```sh
source /etc/lsb-release && echo "deb http://download.rethinkdb.com/apt $DISTRIB_CODENAME main" | sudo tee /etc/apt/sources.list.d/rethinkdb.list
wget -qO- http://download.rethinkdb.com/apt/pubkey.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install rethinkdb
```
### Install the python driver
```sh
pip install rethinkdb
```

### Start the server
```sh
$ rethinkdb
info: Creating directory /home/user/rethinkdb_data
info: Listening for intracluster connections on port 29015
info: Listening for client driver connections on port 28015
info: Listening for administrative HTTP connections on port 8080
info: Server ready
```

### Multiple RethinkDB instances on a single machine
클러스터 구성이 이루어지면, 
 1. 브라우저를 이용하여 localhost:8080 또는 localhost:8081 에 접속해 서버 현황을 볼 수 있다.
 2. 클라이언트는 localhost:28015 또는 localhost:28016 에 연결하여 명령을 실행할 수 있다.
```sh
$ rethinkdb --port-offset 1 --directory rethinkdb_data2 --join localhost:29015
info: Creating directory /home/user/rethinkdb_data2
info: Listening for intracluster connections on port 29016
info: Attempting connection to 1 peer...
info: Connected to server "Chaosknight" e6bfec5c-861e-4a8c-8eed-604cc124b714
info: Listening for client driver connections on port 28016
info: Listening for administrative HTTP connections on port 8081
info: Server ready
```

## A RethinkDB cluster using multiple machines
first machine
```sh
$ rethinkdb --bind all
```
second machine
```sh
$ rethinkdb --join IP_OF_FIRST_MACHINE:29015 --bind all
```

### 주요 옵션
* --bind all : 서버가 바인딩할 아이피 주소
* --http-port 8081 : 웹 관리자 페이지 포트
* --port-offset 1 : 단일 물리 서버에서 다중 인스턴스를 실행할 경우 포트가 겹치지 않기 위해 증가하는 포트 값
* --directory rethinkdb_data2 : rethinkdb 가 사용할 디렉토리 지정 (다른 인스턴스와 겹치면 안됨)
* --join localhost:29015 : 새로운 인스턴스가 합류를 시도할 기존 인스턴스 주소

