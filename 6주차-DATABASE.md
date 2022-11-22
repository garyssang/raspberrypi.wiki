# DB 구축 및 Node-Red 서버와 DB연동하기
## 1.라즈베리파이에 MariaDB 서버 설치하기

![마리아 디비 캡처1](https://user-images.githubusercontent.com/87625884/203224529-2895d5ef-49b0-40ba-a22b-9e44483eb026.PNG)``

`sudo apt-get install mariadb-server`

![YES](https://user-images.githubusercontent.com/87625884/203226177-53eeb3f0-3e08-43d7-8d55-ca5903a32429.jpg)

위 사진을보면 계속 설치할건지 물어보는데 y를 눌러 계속 진행해준다.

## 2.MariaDB 설치 확인 및 실행

![마리아 디비 캡처2](https://user-images.githubusercontent.com/87625884/203226280-5defbb78-8e63-4dab-93e5-19924fb7f251.PNG)

위 사진처럼 DB를 구동시킨후에

`sudo service mysql start`

DB상태를 체크해준다.

`sudo service mysql status`

![마리아 디비 캡처3](https://user-images.githubusercontent.com/87625884/203226589-0e8d93f2-4721-461a-bf31-542579570243.PNG)

위 화면처럼 나오면 잘 작동한다는 뜻이다.

## 3.DB접속

![마리아 디비 캡처4](https://user-images.githubusercontent.com/87625884/203226700-86761089-1148-4394-850c-e268cadfaf86.PNG)

`sudo mysql -u root -p`

위 사진처럼 명령어를 입력한 후에 비밀번호 입력이 나타난다면 공백상태로 엔터를 눌러 들어가준다.

이때 초기 설정한 비밀번호가 없기에 공백으로 설정된것이다.

위와같은 화면이 나타나면 터미널에서 MariaDB명령어를 입력할 수 있다.

## 4.root계정 비밀번호 변경

![마리아 디비 캡처5](https://user-images.githubusercontent.com/87625884/203227239-8efe2494-7b0d-4596-9179-325c9f2860cd.PNG)

`set password for 'root'@'localhost'=password('[패스워드]');`

위처럼 명령어를 입력한 후에 화면과 같은 화면이 나타난다면 성공적으로 비밀번호를 바꾼것이다.

## 5.새 DB 계정 생성

![마리아 디비 캡처6](https://user-images.githubusercontent.com/87625884/203227699-36105d42-9c06-4b05-a36d-33684c26dbd8.PNG)


`CREATE user '[계정명]'@'%' IDENTIFIED BY '[패스원드]'`
위 사진처럼 명령어를 입력해주고 아이디와 패스워드를 입력해주어 새로운 계정을 만든다.

## 6.새로운 DB생성

![마리아 디비 캡처7](https://user-images.githubusercontent.com/87625884/203228119-7b5d2a3c-142d-40ed-8b63-7c959b4dd348.PNG)




`