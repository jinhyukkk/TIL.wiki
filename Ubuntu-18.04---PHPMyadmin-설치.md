## 현재진행상황

AWS에서 가져온 리눅스에 WinSCP와 PuTTY를 이용해서 LEMP환경을 구축하고, 

* ### 설치

`sudo apt-get install phpmyadmin`

설치과정중에 몇가지 물어본다.

사용하는 웹서버 선택 -> NO -> MySQL 비번 설정, 확인

설치 끝

* ### 접속

Configure Nginx

다음, Nginx 가상 호스트 파일을 만들어야합니다. 

`sudo nano /etc/nginx/sites-available/phpmyadmin.conf`

다음 문장을 추가하고 저장

    server {

            listen 80 default_server;
            listen [::]:80 default_server;
            root /var/www/html;

            # Add index.php to the list if you are using PHP
            index index.php index.html index.htm index.nginx-debian.html;

            server_name 192.168.0.111;

            location ~ \.php$ {
               include snippets/fastcgi-php.conf;
               fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
               fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
               include fastcgi_params;
           }
    }

nginx에서 오류 확인

`sudo nginx -t`

오류가 확인되지않으면 다음 문장이 뜬다.

    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful

phpmyadmin 가상 호스트 파일을 활성화하고 다음 명령으로 기본 가상 호스트 파일 제거

`sudo rm -rf /etc/nginx/sites-enabled/default`

`sudo ln -s /etc/nginx/sites-available/phpmyadmin.conf /etc/nginx/sites-enabled/`

nginx 재시작

`sudo systemctl restart nginx`

nginx 상태확인

`sudo systemctl status nginx`

양호한 상태 응답

    ? nginx.service - A high performance web server and a reverse proxy server
       Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
       Active: active (running) since Tue 2019-01-15 11:10:29 UTC; 2min 0s ago
         Docs: man:nginx(8)
      Process: 14871 ExecStop=/sbin/start-stop-daemon --quiet --stop --retry QUIT/5 --pidfile /run/nginx.pid (code=exited, status=0/SUCCESS)
      Process: 14885 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
      Process: 14874 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
     Main PID: 14886 (nginx)
        Tasks: 2 (limit: 1113)
       CGroup: /system.slice/nginx.service
               ??14886 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
               ??14887 nginx: worker process

    Jul 15 11:10:29 ubuntu1804 systemd[1]: Stopped A high performance web server and a reverse proxy server.
    Jul 15 11:10:29 ubuntu1804 systemd[1]: Starting A high performance web server and a reverse proxy server...
    Jul 15 11:10:29 ubuntu1804 systemd[1]: nginx.service: Failed to parse PID from file /run/nginx.pid: Invalid argument
    Jul 15 11:10:29 ubuntu1804 systemd[1]: Started A high performance web server and a reverse proxy server.

* ## Access phpMyAdmin

phpMyAdmin 설치 완료됐고 웹브라우저에서 확인해보자

웹브라우저에 `http://IP주소/phpmyadmin`

MySQL에서 생성한 계정 혹은 만들지않았다면 root계정으로 로그인하면 다음페이지로 넘어간다.

# WOW!