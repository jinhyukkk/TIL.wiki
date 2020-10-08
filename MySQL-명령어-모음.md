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