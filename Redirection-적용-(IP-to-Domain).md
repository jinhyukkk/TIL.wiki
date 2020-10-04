# IP to Domain Redirect

## Setting Up a Default Route In NGINX

`sudo vi /etc/nginx/sites-available/example.com`

아래 문단을 본인 도메인으로 수정해서 메인 서버블록 밑에 붙여넣는다.

    server {
      listen 80 default_server;
      listen [::]:80 default_server;
      server_name _;
    
      return 301 https://www.example.com$request_uri;
    }

Nginx 재시작

`sudo systemctl restart nginx`

이제 웹브라우저 주소창에 IP 주소를 입력하면 도메인이름으로 바뀌면서 접속된다.