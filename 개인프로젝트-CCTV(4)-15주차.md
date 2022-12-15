# 모션감지 CCTV만들기

## 1. motion.conf 파일을 수정하면 항상 motion service를 재시작해야합니다.

### `sudo service motion stop` => 중지하기
### `sudo service motion start` => 시작하기

## 2. motion 백그라운드로 실행합니다. 

### `sudo motion -b ` => daemon mode로 실행하기

![모션10](https://user-images.githubusercontent.com/87625884/207812297-2fbb71db-7d94-494f-9cfd-eae3e956310d.PNG)

## 3. 아래로 포트를 확인해서 8081,8082포트가 Listen상태면 성공입니다.

### `netstat -nlpt`

![모션11](https://user-images.githubusercontent.com/87625884/207812490-74d5d056-4169-4db7-ac3a-e927c979879f.PNG)


![모션12](https://user-images.githubusercontent.com/87625884/207812514-581a81ce-19d7-4b57-8b8c-1694f8c43d11.PNG)

## --> motion 을 감지하면 폴더에 감지된 영상을 녹화해서 저장해줍니다.

![모션14](https://user-images.githubusercontent.com/87625884/207812788-4db5795e-bf8c-40a1-b9ba-6749bd7bec34.PNG)

>> 화질을 낮춰서 화질이 별로 좋지 않습니다.