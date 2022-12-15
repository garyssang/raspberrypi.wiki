# 카메라 오류나는 원인 발견 & 모션 설치하기

=> 저장소 설정을 잘못하였습니다.

### `curl http://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -`

### `sudo nano /etc/apt/sources.list`

![오류](https://user-images.githubusercontent.com/87625884/207789325-82b43e9e-c69e-46b5-9f72-816658d53141.PNG)

다시 재설정을 하였습니다.

![image](https://user-images.githubusercontent.com/87625884/207785734-e92c9a0f-cc71-403e-a865-c5d31f62a0f3.png)

변경하기

### `nopreview = yes`

### 


![image](https://user-images.githubusercontent.com/87625884/207786129-ad0335c6-3b50-40c2-8dfd-043b70e5b96d.png)

## ==> 카메라 작동 확인

![카메라](https://user-images.githubusercontent.com/87625884/207789924-6135cb3e-59d2-4151-a106-63f25dbaeb02.PNG)


## 녹화를 하려면 Start Recording을 클릭하고, 종료를 원하면 Stop Recording을 클릭합니다.

## 녹화를 보고싶으면 Play버튼을 클릭하고, 저장을 원하면 Save as버튼을 클릭합니다.

**이로써 WebRTC사용을 알아보았습니다.

# 모션 설치하기

## 1. 모션을 설치하기

### `sudo apt-get install motion`

![모션1](https://user-images.githubusercontent.com/87625884/207801872-59a19746-5142-42cf-b7ea-48c6316f6b94.PNG)

## 2.motion 설정파일을 수정하기

### `sudo nano /etc/motion/motion.conf`

![모션2](https://user-images.githubusercontent.com/87625884/207802521-99b35d76-092c-4e42-beb0-f19e0d7b0270.PNG)

![모션3](https://user-images.githubusercontent.com/87625884/207802562-3c5abe78-5b2c-4474-87b2-583d386f8f14.PNG)

### (1) daemon 모드를 활성화합니다.

### `daemon on`

![모션4](https://user-images.githubusercontent.com/87625884/207802824-0dd01ff5-8cca-48a4-9a3b-860d4f138816.PNG)

### (2) framerate는 2로 설정합니다. 이 값은 초당 캡처할 수 있는 사진 수입니다. 그러나 많이 늘어나면 CPU부하가 많이 발생합니다.

### `framerate 2`

![모션5](https://user-images.githubusercontent.com/87625884/207802945-a0280bbb-4f95-43f9-bcd2-1d0be36d999b.PNG)

### (3) 모션 감지되면 사진 저장할 경로를 설정합니다.

### `target_dir /home/pi/motion`

![모션6](https://user-images.githubusercontent.com/87625884/207803385-96b3593d-8649-4dbc-a4a7-00605d263863.PNG)

### (4) 모션을 감지하면 네모박스를 그려줄 수 있도록 설정합니다. 
###     이후 네모박스를 Red로 설정합니다.

`locate_motion_mode on`
`locate_motion style redbox`

![모션7](https://user-images.githubusercontent.com/87625884/207810916-59d91d69-4c54-48bb-9c65-e75880af5d56.PNG)

### (5) stream_port를 8081로 설정합니다.

## stream_motion on으로 설정하면 motion을 감지할 수 있습니다.

## stream_localhost off로 설정하면 외부에서도 접근 가능합니다.

![모션8](https://user-images.githubusercontent.com/87625884/207811402-c0a63604-fb1f-455c-a093-488e98e36af8.PNG)

### (6 )webcontrol_port를 8082로 설정합니다.

## webcontrol_localhost off로 설정하면 외부에서도 접근 가능합니다.

=> 이렇게 설정하면 웹 브라우저에서 motion을 설정할 수 있고, 제어할 수 있습니다.

![모션9](https://user-images.githubusercontent.com/87625884/207811618-b91bfcdf-001b-4825-a5bc-7d4c24b41e40.PNG)

