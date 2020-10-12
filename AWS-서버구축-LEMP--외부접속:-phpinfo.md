## 준비

WinSCP와 PuTTY를 설치 한다

## AWS 서버 구축

AWS에 가입을 하고 지역 설정을 서울로 설정한다.

AWS서비스 -> EC2 -> 인스턴스 -> 인스턴스 시작 -> 원하는 OS선택 -> 인스턴스 유형 선택(프리티어) -> 세부정보 구성(Pass) -> 스토리지 추가(프리티어 최대 30GB) -> 태그추가(Pass) -> 보안그룹구성(나중에 설정) -> 검토 -> 시작하기 -> 새 키 페어 생성

## WinSCP 연결 PuTTY

파일 프로토콜을 SFTP로 설정하고 호스트이름에 AWS에서 퍼블릭IPv4주소 확인해서 입력한다.

Amazon Linux 인스턴스 사용자 계정관리에서 사용자이름을 확인하고 입력한다.

고급 -> SSH -> 인증 -> 개인키 파일

위에서 받은 키 페어를 개인키파일에 등록하면 ppk파일로 변경하고 저장된다.

로그인하고 왼쪽위에 파일, 명령 밑에 보면 PuTTY를 실행하는 버튼이 있다.

이제 LINUX환경이 완성되었다.

## LEMP환

# 1. Nginx 설치

`sudo apt update`

`sudo apt install nginx`

HTTP 방화벽 개방

`sudo ufw allow 'Nginx HTTP'`

`sudo ufw status`

**Output**

    Status: active

    To                         Action      From
    --                         ------      ----
    OpenSSH                    ALLOW       Anywhere
    Nginx HTTP                 ALLOW       Anywhere
    OpenSSH (v6)               ALLOW       Anywhere (v6)
    Nginx HTTP (v6)            ALLOW       Anywhere (v6)

이제 Nginx가 설치되었다.

`http://server_domain_or_IP`

IP주소를 입력하면 Nginx 화면이 뜰 것이다.

# 2. MySQL 설치

`sudo apt install mysql-server`

`sudo mysql_secure_installation`

    VALIDATE PASSWORD PLUGIN can be used to test passwords
    and improve security. It checks the strength of password
    and allows the users to set only those passwords which are
    secure enough. Would you like to setup VALIDATE PASSWORD plugin?

    Press y|Y for Yes, any other key for No:

초기 비밀번호를 정할건지 환인하는 듯하다. Y를 눌러주고 엔터를 친다.

    There are three levels of password validation policy:

    LOW    Length >= 8
    MEDIUM Length >= 8, numeric, mixed case, and special characters
    STRONG Length >= 8, numeric, mixed case, special characters and dictionary                  
    file

    Please enter 0 = LOW, 1 = MEDIUM and 2 = STRONG: 1

비밀번호 강도를 얼마나 할것인지 물어본다. 가능하면 강하게 설정하도록 하자.

비밀번호 설정한 후에 mysql 접속

`sudo mysql`

다음 명령을 사용하여 각 mysql 사용자 계정이 사용하는 인증방법을 확인한다.

`SELECT user,authentication_string,plugin,host FROM mysql.user;`

password에 비밀번호를 넣어서 root 계정의 비밀번호를 변경

`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';`

정상적으로 변경되었는지 확인하고 나간다.

`SELECT user,authentication_string,plugin,host FROM mysql.user;`

`exit`

## 3. php-fpm 설치 및 연동

설치

`sudo apt install php-fpm php-mysql`

phpinfo 생성

`sudo vi /var/www/html/index.php`

    <?php
    phpinfo();
    ?>

Nginx, PHP연동

`sudo vi /etc/nginx/sites-available/default`

다음 문단 주석 해제

        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
        }

php7.0으로 되어 있을텐데 php7.2로 수정해준다.

Nginx 재시작

`sudo systemctl restart nginx`

이제 웹브라우저에서 IP주소 뒤에 index.php를 입력하면 phpinfo가 뜬다.
