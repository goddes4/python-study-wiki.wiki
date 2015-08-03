## Nginx + OpenSSL 설치 및 SSL 인증서 만들기

### 인증서 및 개인키 만들기
```sh
$ openssl rsa -in <파일명>.key.secure -out <파일명>.key
```

### 웹서버 구동시 패스워드 무시 하도록 PassPhrase 제거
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