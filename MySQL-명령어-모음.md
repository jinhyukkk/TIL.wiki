# 한글 설정

`sudo vi /etc/mysql/my.cnf`


    [client]

    default-character-set=utf8

    [mysql]

    default-character-set=utf8

    [mysqld]

    collation-server = utf8_unicode_ci

    init-connect='SET NAMES utf8'


    character-set-server = utf8

`service mysql restart`

`show variables like 'char%';`

use starbucksDB

create database starbucksDB

drop table history

DROP SCHEMA starbucksDB;

### ALTER 문으로 PRIMARY KEY 설정

ALTER 문으로 테이블에 새로운 필드를 추가하거나 수정할 때도 PRIMARY KEY 제약 조건을 설정할 수 있습니다.

 
테이블에 새로운 필드를 추가할 때 해당 필드를 기본 키로 설정하는 문법은 다음과 같습니다.

문법

1. ALTER TABLE 테이블이름

   ADD 필드이름 필드타입 PRIMARY KEY

2. ALTER TABLE 테이블이름

   ADD [CONSTRAINT 제약조건이름] PRIMARY KEY (필드이름)

 

또한, 기존에 존재하는 필드를 기본 키로 설정하는 문법은 다음과 같습니다.

문법

1. ALTER TABLE 테이블이름

   MODIFY COLUMN 필드이름 필드타입 PRIMARY KEY

2. ALTER TABLE 테이블이름

   MODIFY COLUMN [CONSTRAINT 제약조건이름] PRIMARY KEY (필드이름)

그리고 기존에 존재하는 필드에 PK가 하나 이상 존재하면 먼저 삭제를 하고 PK가 없는 상태에서 추가를 해야한다.

primary key 삭제하기

alter table 테이블명 drop primary key;


primary key 추가하기

alter table 테이블명 add primary key(컬럼명, 컬럼명);

