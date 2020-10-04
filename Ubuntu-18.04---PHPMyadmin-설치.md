## 현재진행상황

AWS에서 가져온 리눅스에 WinSCP와 PuTTY를 이용해서 LEMP환경을 구축하고, 

* ### 설치

`sudo apt-get install phpmyadmin`

설치과정중에 몇가지 물어본다.

사용하는 웹서버 선택 -> NO -> MySQL 비번 설정, 확인

설치 끝

* ### 접속

Configure Nginx

`sudo ln -s /etc/nginx/sites-available/phpmyadmin.conf /etc/nginx/sites-enabled/`

* ## Access phpMyAdmin

phpMyAdmin 설치 완료됐고 웹브라우저에서 확인해보자

웹브라우저에 `http://IP주소/phpmyadmin`

MySQL에서 생성한 계정 혹은 만들지않았다면 root계정으로 로그인하면 다음페이지로 넘어간다.

# WOW!