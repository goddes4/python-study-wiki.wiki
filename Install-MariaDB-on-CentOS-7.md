### Install MariaDB on CentOS 7
#### yum 저장소 등록
    echo '[mariadb]
    name = MariaDB
    baseurl = http://yum.mariadb.org/10.1/centos7-amd64
    gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
    gpgcheck=1' > /etc/yum.repos.d/MariaDB.repo

#### 설치
    # yum install MariaDB-server

#### 서비스 등록
    # systemctl start mariadb
    # systemctl enable mariadb
    # systemctl status mariadb

#### 비밀번호 설정
    # mysql_secure_installation
