### Bitnami를 이용하여 WAMP환경을 구축한 뒤

### phpinfo 페이지를 포트포워딩하여 외부에서 접속하는 과정
***

_먼저 그냥 넘어갔지만 정확히 알게 된 것._

httpd.conf

<IfModule dir_module>
    DirectoryIndex index.php index.html
</IfModule>


DirectoryIndex 뒤에 먼저오는 index가 127.0.0.1뒤에 파일명 없이 뜬다.







LG U+(엘지유플러스) 공유기(GAPD-7100) portforwarding(포트포워딩)

내부IP와 외부IP

cmd 창에서 ipconfig 입력

무선 LAN 어댑터 Wi-Fi:

   연결별 DNS 접미사. . . . : 
   링크-로컬 IPv6 주소 . . . . : 
   IPv4 주소 . . . . . . . . . :     내부IP
   서브넷 마스크 . . . . . . . : 
   기본 게이트웨이 . . . . . . :    외부IP


chrom 주소창에 나의 외부IP 주소 입력

LG 공유기는 공유기 뒷면에 있는 정보중에 오른쪽 끝에 써있다.

로그인 -> 네트워크설정 -> NAT 설정

포트포워딩 -> 추가

내부IP주소에 IPv4 주소 입력 -> 설정적용


DMZ 서버 -> DMZ 사용함 체크 -> DMZ IPv4 주소를 입력 -> 설정 적용




18 : C5 : 01 : 8C : FF : BF