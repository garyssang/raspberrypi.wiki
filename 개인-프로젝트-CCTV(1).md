# UV4L를 이용하여 모션이 감지되는 CCTV 만들기
 여기서 UV4L은 Userspace Video4Linux의 약자로 framework로서 V4L(API)와 호환이 되는 비디오 장치의 드라이버를 제공하는 모듈을 말합니다.

 V4L은 리눅스에서 비디오 디바이스를 제어하고 사용하기 위한 API입니다.

 최근에는 향상된 버전인 V4L2를 사용합니다.

※API란 운영체제와 응용프로그램 사이의 통신에 사용되는 언어나 메시지 형식을 말합니다.

 기능을 구현 할 필요가 없이 간단하게 사용할 수 있도록 시중에 나와있는 인터페이스 입니다.

###  >>우선 먼저 UV4L을 설치해야합니다.

## 1. 다음 명령어를 입력합니다.
 ###  `curl https://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -`

 ###   `echo "deb https://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main" | sudo tee /etc/apt/sources.list.d/uv4l.list`

이제 시스템을 업데이트하고 패키지를 가져와서 설치할 준비가 되었습니다.

## 2. 최신버전으로 업데이트하기위해서 아래와 같은 코드를 입력합니다.

### ` sudo apt-get update`

### ` sudo apt-get install uv4l uv4l-raspicam`

### `sudo apt-get install uv4l uv4l-raspicam-extras`

![cctv 1](https://user-images.githubusercontent.com/87625884/207611914-a14758d0-25f0-4079-8af3-7cbf27dca6d3.PNG)

![cctv 2](https://user-images.githubusercontent.com/87625884/207611946-8ecd08d8-6629-427b-bf1f-e3422e039b86.PNG)


## 3. 펌웨어를 업데이트합니다.

### `sudo rpi-update`

![cctv 3](https://user-images.githubusercontent.com/87625884/207612686-1d436c8b-03ad-4c70-a205-34899f12ab01.PNG)

![cctv 4](https://user-images.githubusercontent.com/87625884/207613522-251a5a4f-ebb4-4133-afe8-942cb0022275.PNG)

##  4. UV4L을 재시작합니다.

### `sudo service uv4l_raspicam restart`

##  5. UV4서버와 WebRTC 스트리밍 서버(양방향 스트리밍)를 설치합니다.

### `sudo apt-get install uv4l-server uv4l-uvc uv4l-xscreen uv4l-mjpegstream uv4l-dummy uv4l-raspidisp `
### `sudo apt-get install uv4l-webrtc`

![cctv 5](https://user-images.githubusercontent.com/87625884/207614069-0747b847-ff27-4ab1-809a-15176fdc9a39.PNG)

※여기서 WevRTC는 웹 브라우저 간에 플러그인의 도움 없이 서로 통신할 수 있도록 설계된 API입니다.

별도의 프로그램 설치없이 화상통신,음성,채팅이 가능합니다.

##  6. SSL을 구성합니다. 

     >> xmpp-bridge 또한 설치합니다. 

   (넷상의 두 지점간의 통신 규격을 정의한 것으로 실시간 통신을 하여 양 지점의 메시지와 상태값을 쌍방으로 전달합니다.)

    => 이것은 꼭 필요한 모듈입니다.

###  `openssl genrsa -out selfsign.key 2048&& openssl req -new -x509 -key selfsign.key -out selfsign.crt -sha256 `
###  `sudo apt-get install uv4l-xmpp-bridge`

![cctv 6](https://user-images.githubusercontent.com/87625884/207614616-a3c6b8a9-48dc-45a8-ae27-8d2848b8ea24.PNG)

![cctv 9](https://user-images.githubusercontent.com/87625884/207615318-52f6437f-9109-45cd-a76b-10a64ae44066.PNG)


## 7. 모든 설치가 완료됐습니다. 이제 재부팅을 해줍니다.

### `sudo reboot`

![cctv 10](https://user-images.githubusercontent.com/87625884/207615373-21c1f388-a4f1-424d-816c-ec658c9e3c3d.PNG)

## 8. uv4l-server가 제대로 작동하는지 확인하기위해서 8080포트를 확인합니다.

### `netstat -nlpt`

![cctv 11](https://user-images.githubusercontent.com/87625884/207615888-e5c3cc5c-90c5-45f0-876f-757e9a671329.PNG)

### 이렇게 8080포트가 보이게 되면은 잘 작동이 되는 것입니다.

## 9. 미리보기를 제거하려면 아래 파일을 열어서 preview 설정을 해제합니다.

### `sudo nano /etc/uv4l/uv4l-raspicam.conf`

![cctv 12](https://user-images.githubusercontent.com/87625884/207615984-b0c3988a-9ae3-421f-b17f-0a772a5b3f2e.PNG)
