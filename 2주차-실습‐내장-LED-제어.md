# 목차
* 아두이노 IDE 설치

* ESP32 연결

* 내장 LED 점멸 실습

* 후기

# 아두이노 IDE 설치
설치 하는 곳 : [아두이노 IDE](https://www.arduino.cc/en/software)

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/129d2de0-d9d6-4b04-ab28-7118f37ac6cb" width="1000px" height="500px"></img><br/>

# ESP32 연결
1. ESP32를 연결하려면 우선 추가 보드 관리자에 ESP32를 추가해야한다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/75a7fd82-ab2e-4896-aeef-c011275deba1" width="1000px" height="500px"></img><br/>

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/3d98ab62-784b-47f5-944a-f634e11dac86" width="1000px" height="500px"></img><br/>

이런식으로 아래와 같은 URL을 넣고 확인을 눌러주면 된다.

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json

2. 보드매니저에서 ESP32를 다운로드 받는다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/919459e9-5d31-4e99-9825-524fa2e6e336" width="1000px" height="500px"></img><br/>

컴퓨터와 ESP32를 USB케이블로 연결하고 다음과 같이 세팅한다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/85e856ff-3087-45fb-9d6b-df8ae77f8439" width="1000px" height="500px"></img><br/>

알수없음 COM1을 누르고

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/0e387a99-b11d-4aa0-b4dd-e024574d0849" width="1000px" height="500px"></img><br/>

위와 같은 창에서 ESP32 Dev Module을 선택해준다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/8f63ede6-bd76-405c-8979-35b4b3bd55d4" width="1000px" height="500px"></img><br/>

# 내장 LED 점멸 실습

아두이노 IDE에서 파일 -> 예제 -> 01.basics -> Blink로 들어가기

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/f1bf6731-88a0-4313-a197-aec7883c92d4" width="1000px" height="500px"></img><br/>

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/866175db-6e56-43cd-a599-c3b0d188d12b" width="500px" height="100px"></img><br/>

나는 Blink 예제에 (int LED_BUILTIN = 2;) <- 이 코드가 없어서 계속 오류가 났다. 
오류 메세지를 보면 이 scope에 LED_BUILTIN이 선언되지 않았다고 나와있다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/557ee4de-64aa-48ab-8f5b-f9a7f460dd2d" width="1000px" height="500px"></img><br/>

왜 그런지 찾아보니 ESP32에 내장 LED가 초기화가 안돼서 오류 메세지가 나온 것이다. 위 사진은 추가한 코드다.
2로 초기화한 이유는 내장 LED번호가 2이기 때문이다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/de39a714-d481-4a0b-8a95-8dbdc9d3d8f1" width="500px" height="200px"></img><br/>

다시 컴파일을 했는데 또 다른 오류 메세지가 나왔다.이 오류 메세지가 나오면 포트를 확인해 봐야 한다. 
일단 
[https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) 여기에 들어가서 

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/83591ecf-af04-4497-bf01-63644b34aecb" width="700px" height="500px"></img><br/>
위 사진처럼 다운로드에 들어가 파일을 다운 받아야한다. 다운로드 받고 파일 압축을 풀어준다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/e8f42c80-e744-4490-8c97-13a1b3df8c40" width="700px" height="500px"></img><br/>
그리고 장치 관리자에 들어가서 cp210x USB 찾아 우클릭하고 드라이버 업데이트를 눌러준다. 그러면 위 사진처럼 드라이버 찾아보기가 나오는데 저것을 누른다.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/64548a03-0df4-4e7d-be67-adee087e7cc4" width="700px" height="500px"></img><br/>

그다음 우리가 압축을 풀어던 곳에 경로를 밑줄 친곳에 넣어 주면된다.
설치를 완벽하게 끝냈다면 아두이노 IDE에 들어가 포트를 다시 설정하고 실행해 보자.

<img src="https://github.com/kim-tea-nam/Smart_Device/assets/63178138/cb0727a4-433b-4dd0-a4b2-cce9bfe8df40" width="700px" height="200px"></img><br/>

다시 실행해 보면 connecting.... 이라고 나온다. 그럼 ESP32에 BOOT버튼 2초 이상 누르면 업로드가 된다.

https://github.com/kim-tea-nam/Smart_Device/assets/63178138/a54a78c2-9df0-4e99-8854-32a06ef3b7a9

업로드가 됐다면 ESP32에 LED가 점멸 되는지 확인하면 된다.

# 후기
일단은 오류가 있어서 다행이라는 생각이 든다. 왜냐하면 오류가 없었다면 저 코드들에 의미를 모르고 지나쳤을 것 같은 생각이 든다. 그리고 오류를 해결해 보면서 더 깊게 공부해보는 시간을 가질 수 있었다.










