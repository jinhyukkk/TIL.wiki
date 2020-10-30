# 준비

도메인이 `example.com, www.example.com` 형식으로 IP주소와 연결이 되어있어야한다.

# HTTPS 포트 개방

AWS 인스턴스 -> 보안 -> 보안 그룹 -> 인바운드 규칙 편집 -> 규칙 추가

    유형: HTTPS
    소스유형: 위치무관

소스유형을 선택하면 소스는 자동으로 입력이 된다.

위치무관으로하면 보안에 취약하므로 내아이피로 설정해도 무방하다.

규칙저장을 하면 포트가 개방된다.

# Server Block 설정

자신의 Root Directory, html혹은 php 파일, 도메인을 확인해서 수정하고 입력한다.

`sudo vi /etc/nginx/sites-available/example.com`

    server {
            listen 80;
            listen [::]:80;

            root /var/www/html/example.com;  # Root Directory 확인
            index index.html index.htm index.nginx-debian.html;  # 파일명 확인

            server_name example.com www.example.com;  # 도메인 확인

            location / {
                    try_files $uri $uri/ =404;
            }
    }

심볼릭링크 생성

`sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/`

서버이름을 추가하여 발생할 수 있는 문제를 방지하기 위한 설정

`sudo nano /etc/nginx/nginx.conf`

`server_names_hash_bucket_size 64;` 주석 해제

Nginx 테스트하고 재시작

`sudo nginx -t`

`sudo systemctl restart nginx`

# Certbot 설치

`sudo add-apt-repository ppa:certbot/certbot`

`sudo apt install python-certbot-nginx`

# HTTPS 방화벽 개방

`ufw enable`

`sudo ufw status`

Output

    Status: active

    To                         Action      From
    --                         ------      ----
    OpenSSH                    ALLOW       Anywhere                  
    Nginx HTTP                 ALLOW       Anywhere                  
    OpenSSH (v6)               ALLOW       Anywhere (v6)             
    Nginx HTTP (v6)            ALLOW       Anywhere (v6)

이렇게 HTTP만 열려있다면

`sudo ufw allow 'Nginx Full'`

`sudo ufw delete allow 'Nginx HTTP'`

다시확인

`sudo ufw status`

다음과 같이 출력되면 준비가 끝난다.

Output

    Status: active

    To                         Action      From
    --                         ------      ----
    OpenSSH                    ALLOW       Anywhere
    Nginx Full                 ALLOW       Anywhere
    OpenSSH (v6)               ALLOW       Anywhere (v6)
    Nginx Full (v6)            ALLOW       Anywhere (v6)

# Let's Encrypt, Certbot 설치

`sudo certbot --nginx -d example.com -d www.example.com`

Output

    Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.
    -------------------------------------------------------------------------------
    1: No redirect - Make no further changes to the webserver configuration.
    2: Redirect - Make all requests redirect to secure HTTPS access. Choose this for
    new sites, or if you're confident your site works on HTTPS. You can undo this
    change by editing your web server's configuration.
    -------------------------------------------------------------------------------
    Select the appropriate number [1-2] then [enter] (press 'c' to cancel):

1번은 No redirect 2번은 Redirect, Redirect를 하게 되면 모든 요청이 HTTPS로 접근한다. 특별한 이유 없으면 2번으로 하자

Output

    IMPORTANT NOTES:
     - Congratulations! Your certificate and chain have been saved at:
       /etc/letsencrypt/live/example.com/fullchain.pem
       Your key file has been saved at:
       /etc/letsencrypt/live/example.com/privkey.pem
       Your cert will expire on 2018-07-23. To obtain a new or tweaked
       version of this certificate in the future, simply run certbot again
       with the "certonly" option. To non-interactively renew *all* of
       your certificates, run "certbot renew"
     - Your account credentials have been saved in your Certbot
       configuration directory at /etc/letsencrypt. You should make a
       secure backup of this folder now. This configuration directory will
       also contain certificates and private keys obtained by Certbot so
       making regular backups of this folder is ideal.
     - If you like Certbot, please consider supporting our work by:

       Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
       Donating to EFF:                    https://eff.org/donate-le

위에보면 다음과 같은 ssl 인증서 위치를 확인할 수 있는데 잘 기억해 두도록 하자.

`/etc/letsencrypt/live/example.com/fullchain.pem`

`/etc/letsencrypt/live/example.com/privkey.pem`

위에 과정을 잘 따라왔다면 도메인을 입력하면 HTTPS로 접근할 수 있을 것이다.

만약에 접근이 안된다면 웹브라우저 쿠키 삭제를 하고 다시 시도 해보도록한다.