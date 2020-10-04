## 지금까지 과정

하나의 도메인을 등록 하고 서브도메인 두개를 만들어서 각각 다른 폴더에 접근하여 동시에 다른 화면을 띄울 수 있도록 한다.

## DNS 설정

먼저 도메인사이트(나는 가비아에서 했다)에서 DNS 설정을 해준다.

DNS관리 -> DNS 설정으로 가서

`타입:CNAME 호스트:www위치에 올 문자 값/위치:example.com(본인 도메인) TTL:600(기본값)`

이렇게 설정하고 우선순위랑 서비스는 건드리지 않았다.

나는 호스트를 product와 test로 했다.

## Root Directory 생성

1. 폴더,파일 생성

`sudo mkdir /var/www/html/product`

`sudo vi /var/www/html/product/product.html`

2. 서버블록 생성

`cd /etc/nginx/sites-available`

`/etc/nginx/sites-available$ sudo cp default product`

`/etc/nginx/sites-available$ sudo vi product`

    server {
            listen 80;
            listen [::]:80;
            root /var/www/html/*product;
            index *product.html;
            server_name *product.example.com;
            location / {
                    try_files $uri $uri/ =404;
            }
            location ~ \.php$ {
                    include snippets/fastcgi-php.conf;
                    fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
            }

주석 해제해야 할 부분들은 하고 추가하면서 위와 같은 폼으로 만들어준다.
*표 부분들을 자신의 도메인과 폴더로 변경하자

3. 심볼릭 링크 생성

`/etc/nginx/sites-available$ sudo ln -s /etc/nginx/sites-available/product /etc/nginx/sites-enabled/`

`/etc/nginx/sites-available$ sudo systemctl restart nginx`

4. 위와 같은 방식을 한번더 반복

`/etc/nginx/sites-available$ sudo mkdir /var/www/html/test`

`/etc/nginx/sites-available$ sudo vi /var/www/html/test/test.html`

`/etc/nginx/sites-available$ sudo cp product test`

`/etc/nginx/sites-available$ sudo vi test`

`/etc/nginx/sites-available$ sudo ln -s /etc/nginx/sites-available/test /etc/nginx/sites-enabled/`

`/etc/nginx/sites-available$ sudo systemctl restart nginx`

## ssl 등록을 해서 https 적용

`sudo certbot --nginx -d product.doong.shop -d test.doong.shop`