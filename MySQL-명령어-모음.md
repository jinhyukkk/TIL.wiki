# 한글 설정

MySQL을 사용하다보면 기본적인 설정으로는 한글이 깨져 보인다.

1. 데이터베이스 생성 시 설정

`mysql> create database DB_NAME default character set utf8 collate utf8_general_ci;`

DB_NAME은 데이터베이스명을 뜻한다.

2. 기존 생성되어 있는 데이터베이스의 설정

`mysql> alter database DB_NAME default character set utf8 collate utf8_general_ci;`


3. 테이블 생성 시 설정

    mysql> create table TABLE_NAME (
        -> id int(4) primary key,
        -> ...
        -> ) default character set utf8 collate utf8_general_ci;
    TABLE_NAME 역시 테이블명을 뜻한다.

4. 기존 생성되어 있는 테이블의 설정

`mysql> alter table TABLE_NAME default character set utf8 collate utf8_general_ci;`


show variables like 'char%';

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

