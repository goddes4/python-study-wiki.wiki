## Nginx + OpenSSL 설치 및 SSL 인증서 만들기

### 웹서버 구동시 패스워드 무시 하도록 PassPhrase 제거
```sh
$ openssl rsa -in <파일명>.key.secure -out <파일명>.key
```

### 인증서 및 개인키 만들기
```sh
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt
```
nginx.conf
```
server {
	listen       443;
	server_name  localhost;

	ssl     on;
	ssl_certificate /etc/nginx/ssl/nginx.crt;
	ssl_certificate_key /etc/nginx/ssl/nginx.key;
}
```

### Chrome 브라우저에서 ERR_CERT_COMMON_NAME_INVALID 오류나는 경우
![](https://drive.google.com/open?id=0B6aMV4vLhaa2NG11RUdoOWJzUkE)
```sh
openssl req \
    -newkey rsa:2048 \
    -x509 \
    -nodes \
    -keyout server.key \
    -new \
    -out server.crt \
    -subj /CN=eslserver.biz \
    -reqexts SAN \
    -extensions SAN \
    -config <(cat /usr/lib/ssl/openssl.cnf \
        <(printf '[SAN]\nsubjectAltName=DNS:eslserver.biz')) \
    -sha256 \
    -days 3650
```