# 준비

DataGrip을 기준으로 설명 할 것이고 WorkBench로도 가능하다.

# MySQL user 생성

보안상 root가 아닌 다른 계정을 만드는게 좋고 이미 만들었다면 건너뛰어도 된다.

먼저 root로 접속

`mysql -u root -p`

IP, Password 생성

`create user '아이디'@'%' identified by '비밀번호';`

%는 외부접근을 허용하는 것이고 localhost는 로컬서버에서만 접근이 가능하다.

`use mysql;`

`select host, user from user;`

계정 생성이 잘 되었는지 확인

권한부여

    grant all privileges on *.* to '아이디'@'%'; // 모든 데이터베이스의 모든 테이블에 대한 권한 부여(*.* 이 모든 테이블이란 뜻이다.) 
    grant all privileges on DB이름.* to '아이디'@'%'; //  특정 DB에 대한 모든 권한 부여.
    grant select, insert, update on DB이름.* to '아이디'@'%'; // 특정 DB에 대한 특정 권한(select,insert,update) 부여.
    FLUSH PRIVILEGES; // 변경한 권한을 즉시 반영시켜주는 명령어 

이제 다음 명령어로 일반계정 접속 가능하다.

`mysql -u '아이디' -p`

# 포트 개방, 주석처리

AWS에서 3306에 대한 포트를 열어줘야한다.

`sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf`

mysql 관리 파일에 들어가면 밑에 문장이 있을텐데 문장 앞에 #을 추가해서 주석 처리하자.

`bind-address          = 127.0.0.1`

위 문장이 주석처리가안되어 있으면 로컬에서만 접속이 가능하다.

`sudo service mysql restart`

mysql 재시작해주면 완성

# MySQL 외부접속

File -> New -> DataSouce -> MySQL

host에 IP주소를 입력하면 port는 자동으로 변경된다.

일반계정으로 User와 Password에 입력해주고 밑에 Test Connection을 누르면 초록색 체크와 함께 밑에 문단처럼 뜨면 성공이다.

    DBMS: MySQL (ver. 5.7.31-0ubuntu0.18.04.1)
    Case sensitivity: plain=exact, delimited=exact
    Driver: MySQL Connector/J (ver. mysql-connector-java-8.0.21 (Revision: 33f65445a1bcc544eb0120491926484da168f199), JDBC4.2)
    Ping: 72 ms
    SSL: yes

위에 문단 말고 빨간글씨로 오류가 뜨면 실패한 것이다.

나는 위에 방법들은 모두 실행 했는데도 불구하고 계속 해결이 안되서 이 문제 때문에 다시 인스턴스를 생성해서 만들었다.

출처: https://velog.io/@max9106/MySQL-%EC%9C%A0%EC%A0%80-%EC%83%9D%EC%84%B1-sgk5cplhit