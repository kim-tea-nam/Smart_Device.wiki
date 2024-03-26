# 목차
> 1. ESP32 실습키트
>    * 구성품 
>    * ESP32 설명
> 2. 실습    
>    * LEDPIN 점멸 (디지털 출력)
>    * LEDPIN 점멸 (아날로그 출력)
>    * 버튼으로 LED 키기
>    * 가변저항 모듈로 LED 밝기 조절
> 3. 후기

# 1. ESP32 실습키트

### 구성품

![구성품1](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/1cb958bc-d410-449d-8420-e889e1cc77dd)
![구성품2](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/bd201f59-574a-49ae-8120-86faad312f22)

### ESP32 설명

ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39) 제외한 모든 핀을 디지털 출력과    
아날로그 출력으로 사용할 수 있습니다. 아두이노와 동일하게 PWM 출력을 지원하며,    
추가로 DAC(Digital-to-Analog Converter)를 지원합니다

![ESP](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/270ee2db-60d4-42cd-b78b-365412ae7160)

# 2. 실습

***

### LEDPIN 점멸 (디지털 출력)

준비물: ESP32, ESP32 확장실드, led 모듈, 점퍼 케이블

### 회로

![실습1회로](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/f850c524-1693-46c4-a3d3-c1b66f2c461c)


### 실습 코드

![실습코드1](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/b2856ad6-aa21-45d2-85eb-1c50ad957bcc)

코드를 입력해서 ESP32에 업로드하고 LED에 불이 들어오는지 확인한다.

***

### 결과

https://github.com/kim-tea-nam/Smart_Device/assets/63178138/b84c4e7f-0340-4dd5-8680-83a8ee8d7657

***

### LEDPIN 점멸 (아날로그 출력)

준비물: ESP32, ESP32 확장실드, led 모듈, 점퍼 케이블

### 회로

![실습1회로](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/f850c524-1693-46c4-a3d3-c1b66f2c461c)

### 실습 코드

![실습코드2](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/ab914cb7-d5b2-4492-88fe-176f3100769f)

> 이 코드는 PWM제어를 나타냈다.
> PWM란 Pulse Width Modulation의 약자로 펄스 폭 변조를 말한다.    
> 쉽게 말해, 디지털 신호를 아날로그 신호처럼 흉내 내는 것이라고 보면 된다.형광등을 예로 들어보면, 형광등은 60Hz로 켜졌다 꺼졌다를 계속 반복하고 있다.    
> 하지만 사람들은 그것을 인지하지 못한다. 왜냐면 사람들의 시각으로는 60Hz의 깜빡임을 인지할 수 없기 때문에 항상 켜져 있는 것으로 인식하게 된다.

### PWM방식

![PWM방식](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/537a3f1c-6da3-440a-9acf-e05c4884c56d)


코드를 입력해서 ESP32에 업로드하고 LED에 불이 들어오는지 확인한다.

***

### 결과

https://github.com/kim-tea-nam/Smart_Device/assets/63178138/5f3d754e-4d53-403b-8f58-a0e3e722dbfb

영상을 보면 LED에 빛이 작아지고 커지는 것을 볼 수 있을 것이다.

***

### 버튼으로 LED 키기

준비물: ESP32, ESP32 확장실드, led 모듈, 점퍼 케이블, 버튼 모듈

### 회로

![실습회로3](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/7f64d783-7126-49f4-acae-ae2c6ec629e3)

### 실습 코드

![실습코드3](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/7c8ba476-1310-4e4b-96b0-ea23fd5701e6)

코드를 입력해서 ESP32에 업로드하고 LED에 불이 들어오는지 확인한다.

***

### 결과

https://github.com/kim-tea-nam/Smart_Device/assets/63178138/c6daabfc-ad21-421b-8a5f-0fbda55086a1

***

### 가변저항 모듈로 LED 밝기 조절

준비물: ESP32, ESP32 확장실드, led 모듈, 점퍼 케이블, 가변저항 모듈

### 회로

![실습회로4](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/6afcf845-802a-402a-a5b8-b8efbe0b2401)

### 실습 코드

![실습코드4](https://github.com/kim-tea-nam/Smart_Device/assets/63178138/8b58c2a0-3c37-461f-bf3f-b61f046acd9f)


코드를 입력해서 ESP32에 업로드하고 LED에 불이 들어오는지 확인한다.

***

### 결과

https://github.com/kim-tea-nam/Smart_Device/assets/63178138/f7b64e88-7220-41c1-a05f-48ed4debaafb

***

# 3. 후기

다양한 모듈을 통해 회로도를 이해하고 디지털 출력을 아날로그 출력으로 바꾸는 방식인 PWM에 대해서도 공부해 보는 시간이었다.
이해한 내용을 바탕으로 다른 모듈도 사용할 수 있을 것 같다.



