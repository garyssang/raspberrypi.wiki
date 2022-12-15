# 카메라 오류나는 원인 발견 & 모션 설치하기

=> 저장소 설정을 잘못하였습니다.

### `curl http://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -`

### `sudo nano /etc/apt/sources.list`

![오류](https://user-images.githubusercontent.com/87625884/207789325-82b43e9e-c69e-46b5-9f72-816658d53141.PNG)

다시 재설정을 하였습니다.

![image](https://user-images.githubusercontent.com/87625884/207785734-e92c9a0f-cc71-403e-a865-c5d31f62a0f3.png)

변경하기

### `nopreview = yes`

![image](https://user-images.githubusercontent.com/87625884/207786129-ad0335c6-3b50-40c2-8dfd-043b70e5b96d.png)

## ==> 카메라 작동 확인

![카메라](https://user-images.githubusercontent.com/87625884/207789924-6135cb3e-59d2-4151-a106-63f25dbaeb02.PNG)


## 녹화를 하려면 Start Recording을 클릭하고, 종료를 원하면 Stop Recording을 클릭합니다.

## 녹화를 보고싶으면 Play버튼을 클릭하고, 저장을 원하면 Save as버튼을 클릭합니다.

**이로써 WebRTC사용을 알아보았습니다.