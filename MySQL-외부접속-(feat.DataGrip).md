# 준비

DataGrip을 기준으로 설명 할 것이고 WorkBench로도 가능하다.

# MySQL user 생성

보안상 root가 아닌 다른 계정을 만드는게 좋고 이미 만들었다면 건너뛰어도 된다.

먼저 root로 접속

`mysql -u root -p'

IP, Password 생성

`create user '아이디'@'%' identified by '비밀번호';`

%는 모든 권한

권한부여

    grant all privileges on *.* to '아이디'@'%'; // 모든 데이터베이스의 모든 테이블에 대한 권한 부여(*.* 이 모든 테이블이란 뜻이다.) 
    grant all privileges on DB이름.* to '아이디'@'%'; //  특정 DB에 대한 모든 권한 부여.
    grant select, insert, update on DB이름.* to '아이디'@'%'; // 특정 DB에 대한 특정 권한(select,insert,update) 부여.
    FLUSH PRIVILEGES; // 변경한 권한을 즉시 반영시켜주는 명령어 

이제 다음 명령어로 일반계정 접속 가능하다.

`mysql -u '아이디' -p`

# MySQL 외부접속

File -> New -> DataSouce -> MySQL

host에 IP주소를 입력하면 port는 자동으로 변경된다.

일반계정으로 User와 Password에 입력해주고 OK 누르면 연결 된다.