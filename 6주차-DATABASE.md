# DB 구축 및 Node-Red 서버와 DB연동하기

## 1.라즈베리파이에 MariaDB 서버 설치하기

![마리아 디비 캡처1](https://user-images.githubusercontent.com/87625884/203224529-2895d5ef-49b0-40ba-a22b-9e44483eb026.PNG)``

`sudo apt-get install mariadb-server`

![YES](https://user-images.githubusercontent.com/87625884/203226177-53eeb3f0-3e08-43d7-8d55-ca5903a32429.jpg)

위 사진을보면 계속 설치할건지 물어보는데 y를 눌러 계속 진행해준다.

## 2.MariaDB 설치 확인 및 실행하기

![마리아 디비 캡처2](https://user-images.githubusercontent.com/87625884/203226280-5defbb78-8e63-4dab-93e5-19924fb7f251.PNG)

위 사진처럼 DB를 구동시킨후에

`sudo service mysql start`

DB상태를 체크해준다.

`sudo service mysql status`

![마리아 디비 캡처3](https://user-images.githubusercontent.com/87625884/203226589-0e8d93f2-4721-461a-bf31-542579570243.PNG)

위 화면처럼 나오면 잘 작동한다는 뜻이다.

## 3.DB접속하기

![마리아 디비 캡처4](https://user-images.githubusercontent.com/87625884/203226700-86761089-1148-4394-850c-e268cadfaf86.PNG)

`sudo mysql -u root -p`

위 사진처럼 명령어를 입력한 후에 비밀번호 입력이 나타난다면 공백상태로 엔터를 눌러 들어가준다.

이때 초기 설정한 비밀번호가 없기에 공백으로 설정된것이다.

위와같은 화면이 나타나면 터미널에서 MariaDB명령어를 입력할 수 있다.

## 4.root계정 비밀번호 변경하기

![마리아 디비 캡처5](https://user-images.githubusercontent.com/87625884/203227239-8efe2494-7b0d-4596-9179-325c9f2860cd.PNG)

`set password for 'root'@'localhost'=password('[패스워드]');`

위처럼 명령어를 입력한 후에 화면과 같은 화면이 나타난다면 성공적으로 비밀번호를 바꾼것이다.

## 5.새 DB 계정 생성하기

![마리아 디비 캡처6](https://user-images.githubusercontent.com/87625884/203227699-36105d42-9c06-4b05-a36d-33684c26dbd8.PNG)

`CREATE user '[계정명]'@'%' IDENTIFIED BY '[패스원드]'`
위 사진처럼 명령어를 입력해주고 아이디와 패스워드를 입력해주어 새로운 계정을 만든다.

## 6.새로운 DB생성하기

![마리아 디비 캡처7](https://user-images.githubusercontent.com/87625884/203228119-7b5d2a3c-142d-40ed-8b63-7c959b4dd348.PNG)

`CREATE DATABASE [DB명] CHARACTER SET utf8 collate utf8_general_ci;`

위 명령어를 입력하여 새로운 DB를 생성해준다.

## 7.DB 계정에 권한 부여하기

생성한 계정에 관리자 권한을 부여하여 DB를 관리할 수 있도록 한다.

![마리아 디비 캡처8](https://user-images.githubusercontent.com/87625884/203230691-d8c43cec-ba5d-4d62-922a-ed73ccf39c20.PNG)

`grant all privileges on [DB명].* to '[계정명]'@'%';`

위 명령어는 계정이 DB의 모든 테이블에 접근할 수 있게 해주는 명령어이다.

![마리아 디비 캡처9](https://user-images.githubusercontent.com/87625884/203230773-0133f557-dcf5-4d9c-a804-bcff04fd916e.PNG)

`grant all privileges on *.* to [계정명]@'%'identified by '[패스워드]';`

위 명령어는 pi계정이 원격 클라이언트에서 패스워드를 통해 접근할 수 있도록 권한을 부여하는 명령어이다.

![마리아 디비 캡처10](https://user-images.githubusercontent.com/87625884/203234187-83f74cb7-4845-46e1-912b-9ce1c7843d69.PNG)

`flush privileges;`

위 명령어는 계정에 부여한 권한을 즉시 활성화 시키는 명령어이다.

## 8.생성한 계정으로 DB접속하기

![마리아 디비 캡처11](https://user-images.githubusercontent.com/87625884/203234442-1098bf98-eba4-4a9f-9ee4-ad625fdf60dc.PNG)

exit 명령으로 나와서  `mysql -u [계정명] -p` 명령어를 입력하여 생성한 계정에 들어가준다.

설정한 비밀번호를 입력한 후에 위 화면처럼 나타나면 성공이다.

## 9.데이터베이스 목록을 출력하기

![마리아 디비 캡처12](https://user-images.githubusercontent.com/87625884/203235649-4301e7cd-7be3-414f-b7d4-4028a5e678b2.PNG)

`show databases;`이렇게 입력한 후에 위 사진처럼 이전에 생성한 데이터베이스가 있는지 확인한다.

## 10.사용할 데이터베이스 선택하기

![마리아 디비 캡처13](https://user-images.githubusercontent.com/87625884/203236125-62797e6d-a3d9-4ee8-a852-187b44ad84a9.PNG)

`use [DB명];` 이렇게 작성한 후 위 사진처럼 나타나면 데이터베이스가 선택된것이다.

## 11.데이터베이스에 테이블 생성

![마리아 디비 캡처14](https://user-images.githubusercontent.com/87625884/203236721-e1b013c8-a067-44d4-aad4-aa74dc7fe7d5.PNG)

`CREATE TABLE [테이블명](sensor varchar(30) not null, collect_time datetime not null, temp_c float, temp_f float, humidity float);`

위에 사진처럼 새로운 테이블을 생성해준다.

## 12.생성한 테이블 확인하기

![마리아 디비 캡처15](https://user-images.githubusercontent.com/87625884/203236966-eecdf07b-5a95-4bd2-9521-bbc939924349.PNG)

`show tables;`
위 명령어를 입력하면 위 사진처럼 생성한 테이블 목록이 나타난다.

## 13.테스트 데이터 입력하기

![마리아 디비 캡처16](https://user-images.githubusercontent.com/87625884/203237193-825fb481-7b01-4c8a-957a-398ee95b850b.PNG)

`INSERT INTO [테이블명] VALUES('[센서 정보]','[시각 정보]',[섭씨 온도],[화씨 온도],[습도]);`

## 14.테이블 정보와 테스트 데이터 확인하기

![마리아 디비 캡처17](https://user-images.githubusercontent.com/87625884/203237545-9ef55cc2-b7a9-4d81-9008-8feb61227804.PNG)

`describe collect_data;`
11번에서 입력한 테이블의 필드와 속성이 잘 나타나는 것을 알 수 있다.

`select * from collect_data;`
실제 정보를 가져오기 위해 위 명령어를 입력해준다.

![마리아 디비 캡처18](https://user-images.githubusercontent.com/87625884/203237805-e4670509-1720-4e63-b53b-a64edfc2cc8c.PNG)

`truncate collect_data;`
임의로 저장된 데이터를 삭제해주기 위해 위 명령어를 수행해준다.

`select * from collect_data;`
위 명령어를 실행하여 데이터가 잘 삭제되었는지 확인해준다.

## 15.Node-red 실행하기

![마리아1](https://user-images.githubusercontent.com/87625884/203238297-cf6f9f62-fe1b-430b-9c51-ba70c62e4b96.PNG)

`node-red-start`
명령어를 실행하고 사이트로 들어가준다.

## 16.노드 구성하기

![마리아2](https://user-images.githubusercontent.com/87625884/203238419-c1afe02a-33f5-47b9-9c47-e7499d2d82f3.PNG)
 
필요한 노드들을 입력해준다.

![마리아3](https://user-images.githubusercontent.com/87625884/203238464-6e31b4e9-a3fb-4d9c-a7e7-ada84d2a8a54.PNG)

타임스탬프를 설정해준다.

![마리아4](https://user-images.githubusercontent.com/87625884/203238534-c6e43566-c41e-4980-8e6f-9ad377fc1317.PNG)

위 사진처럼dht11도 설정해준다.

## 17.mysql노드 설치하기

![마리아5](https://user-images.githubusercontent.com/87625884/203238649-7e43ffe7-a532-45b5-a56f-fe23e8a95276.PNG)

팔렛트 관리로 들어가 mysql을 검색한 다음 위 사진에 나타난 node-red-node-mysql노드를 다운 받아준다.

## 18.mysql 노드로 DB와 Node-Red연동하기

![마리아6](https://user-images.githubusercontent.com/87625884/203238952-207068e0-e1bd-4106-98cc-fb57140f875d.PNG)

mysql노드를 가져온다.

![마리아7](https://user-images.githubusercontent.com/87625884/203239013-9a09676a-cc4a-4015-ba1a-9619ccda73ae.PNG)

연필 버튼을 누른후 설정으로 들어가서 바꿔준다.

![마리아8](https://user-images.githubusercontent.com/87625884/203239098-6fba2e62-2705-41c9-99b6-6902577a98cb.PNG)

DB설치시 설정했던 계정, 아이디, 패스워드 모두 입력해준 다음 완료 버튼을 누르고 배포하기를 누른다.
원래는 연결이 되면 connected 가 나타나야하는데 연결이 안된다.

![마리아9](https://user-images.githubusercontent.com/87625884/203239330-0238c4c9-ff75-4831-a0cd-4ce5e6082448.PNG)

최종 노드를 구성하기 위해 각 노드들을 연결하는데 오류가 나서 데이터가 데이터베이스에 저장이 잘 안된것같다.


