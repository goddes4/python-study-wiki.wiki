
### Install Postgresql 9.6 on CentOS 7
#### 버전에 맞는 저장소 설치
```sh
# wget https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
# yum install pgdg-centos96-9.6-3.noarch.rpm
```
#### 설치 가능한 패키지 검색
```sh
# yum list postgres*
```
#### 패키지 설치
```sh
# yum install postgresql96-server
```
#### 
```sh
# vi /var/lib/pgsql/9.6/data/postgresql.conf
```
#### 방화벽 설정
```sh
# firewall-cmd --permanent --zone=public --add-port=5432/tcp
# firewall-cmd --reload
```
#### DB 생성
```sh
# /usr/pgsql-9.6/bin/postgresql96-setup initdb
```
#### 서비스 등록 및 시작
```sh
# systemctl enable postgresql-9.6.service
# systemctl start postgresql-9.6.service
```
### db 계정 추가
#### 사용자 등록
```sh
# adduser sentry
```
#### sentry 용 계정과 DB 를 생성하기 위해 pgsql 프롬프트를 구동
```sh
# su postgres
# psql -U postgres
```
#### "postgres=#" 프롬프트에서 사용자와 database 를 생성하고 권한을 부여
```sh
# create user sentry;
# create database sentrydb ENCODING 'UTF-8' ;
# GRANT ALL PRIVILEGES ON DATABASE sentrydb TO sentry;
```
#### 사용자 DB 암호 설정
```sh
# \password sentry 
```
