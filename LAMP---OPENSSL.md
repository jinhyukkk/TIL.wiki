# Openssl 설치

openssl 업데이트 → mysql설치 → apache설치 → php설치

***

 
openssl은 os를 minimal로 설치하더라도 반드시 설치가 되어있다.

그래서 사실 os를 설치하자마자 바로 업데이트해주면 좋은게 openssl이다.

 
## 1. Openssl 버전확인

[root@localhost ~]#  openssl version

OpenSSL 1.0.2k-fips  26 Jan 2017

 
설치전 필수 설치

[root@localhost ~]# yum install perl gcc

기존 설치된 위치 확인

[root@localhost ~]# which openssl

/usr/bin/openssl
 
## 2. Openssl 최신버전 설치

openssl 다운로드사이트에 접속

https://www.openssl.org/source/

최신 버전 다운로드 링크를 복사한 뒤

[root@localhost ~]# cd /usr/local/src

[root@localhost src]# wget https://www.openssl.org/source/openssl-1.1.1h.tar.gz 
                         (해당링크는 항상바뀌니 직접 사이트에 접속후 링크 복사)

[root@localhost src]# tar -xvzf openssl-1.1.1h.tar.gz

[root@localhost src]# cd openssl-1.1.1h

[root@localhost openssl-1.1.1h]# ./config --prefix=/usr/local/ssl --openssldir=/usr/local/ssl shared

[root@localhost openssl-1.1.1h]# make

[root@localhost openssl-1.1.1h]# make install

## 3. 기존 openssl 이름 변경
[root@localhost openssl-1.1.1h]# mv /usr/bin/openssl /usr/bin/openssl1.0.2k

## 4. 새로 설치한 버전 심볼릭 링크 생성
[root@localhost openssl-1.1.1h]# ln -s /usr/local/ssl/bin/openssl /usr/bin/openssl

## 5. 새로 설치한 라이브러리 등록
[root@localhost openssl-1.1.1h]# vi /etc/ld.so.conf.d/openssl-1.1.1h.conf (새로운파일 생성)

/usr/local/ssl/lib

## 6. 동적 링크 생성
[root@localhost openssl-1.1.1h]# ldconfig -v
 

openssl 업데이트 완료


## 7. 새로 설치된 openssl을 위한 실행 환경 등록

[root@localhost ~]# vi /etc/profile.d/openssl.sh

#Set OPENSSL_PATH
OPENSSL_PATH=/usr/local/ssl/bin
export OPENSSL_PATH
PATH=$PATH:$OPENSSL_PATH
export PATH

## 7.1  위에 만든 쉘스크립트를 실행해서 $PATH에 등록

[root@localhost ~]# chmod +x /etc/profile.d/openssl.sh
[root@localhost ~]# source /etc/profile.d/openssl.sh
[root@localhost ~]# echo $PATH
[root@localhost ~]# which openssl

## 8. Testing

[root@localhost ~]# openssl version -a
OpenSSL 1.1.1h  22 Sep 2020
built on: Thu Sep 24 13:06:43 2020 UTC
platform: linux-x86_64
options:  bn(64,64) rc4(16x,int) des(int) idea(int) blowfish(ptr) 
compiler: gcc -fPIC -pthread -m64 -Wa,--noexecstack -Wall -O3 -DOPENSSL_USE_NODELETE -DL_ENDIAN -DOPENSSL_PIC -DOPENSSL_CPUID_OBJ -DOPENSSL_IA32_SSE2 -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_MONT5 -DOPENSSL_BN_ASM_GF2m -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DKECCAK1600_ASM -DRC4_ASM -DMD5_ASM -DAESNI_ASM -DVPAES_ASM -DGHASH_ASM -DECP_NISTZ256_ASM -DX25519_ASM -DPOLY1305_ASM -DNDEBUG
OPENSSLDIR: "/usr/local/ssl"
ENGINESDIR: "/usr/local/ssl/lib/engines-1.1"
Seeding source: os-specific


출처: https://blanche-star.tistory.com/entry/APM-설치-openssl-최신버전설치소스설치-shared설치?category=838270 [순백염소]
https://projin.tistory.com/303