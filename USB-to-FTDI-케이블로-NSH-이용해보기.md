# Serial 5 포트를 이용한 NSH

원래는 이용하지 않으려고 했지만, 디버깅도 그렇고 가끔마다 MavProxy를 통한 NSH가 제대로 동작하지 않을 때가 있었다. 예로 예제의 printf 문을 이용시에 module load nsh 명령어로 nsh 로드가 되지 않았다. 어쩔 수 없이 이런 때를 대비해서 USB to FTDI를 이용하기로 했다. 거기다 넷에서 우연히 히로세 사의 DF13 커넥터의 편단으로 처리된 와이어와 커넥터를 소량으로 파는 곳을 찾았다. 해당 커낵터를 소량 구매해서 필요할 때 Pixhawk의 커넥터로 이용하기로 했다. 

## Serial 4/5 포트와 USB to FTDI 케이블 연결  

딱히 FTDI 칩셋 뿐만 아니라 여타 USB to Serial용 으로 나온 것들을 사용해도 된다.

Pixhawk에는 Serial(UART) 통신을 별도로 할 수 있는 Serial 포트가 두개 마련되어 있다. 유사시에는 복수의 UART장비를 연결할 수 있도록 하고, 디버깅 시에 이용하기 위한 모니터링용 포트다. 이는 Pixhawk의 'Serial 4/5' 라고 적혀있는 곳을 이용하면 된다.

![](http://i.imgur.com/ASuCu9s.jpg)  
(Pixhawk 의 Serial 4/5 포트의 핀맵)  

NSH를 이용할 경우 'Serial 5'를 이용하도록 되어있다.  
ArduPilot 쪽 문서를 봐보았지만, 해당 문서에 나와있는 FTDI와 Pixhawk 연결도가 이상했다. 그 연결도를 보고 따라했다가 잘 안되어 핀맵을 찾아보니 ArduPilot 쪽 문서의 이미지 연결도는 'Serial 4'에 연결하는 연결도로, 위 이미지 대로 Serial 5 쪽에 연결하도록 하니 잘 프린트 됬다.  

당연하지만 Pixhawk 의 RX는 USB to FTDI 쪽의 TX, TX는 USB to FTDI 쪽의 RX에 연결해주어야 한다.

## 시리얼 터미널(HTerm)을 이용해 통신해보기

우분투 환경에서 어떤 시리얼 터미널 프로그램을 이용해야 편할까 이것저것 궁리해봤다.  
minicom의 경우 많이들 이용하는 프로그램이지만 나의 경우 상당히 불편했다.  
(tmux로 분리하고 VIM이랑 왔다갔다 하면서 쓰는게 꽤 불편했다. 조작도 그렇고)  
그래서 선택한 프로그램이 HTerm 이다.

GUI 프로그램이며 설치도 쉽다. 그냥 실행파일 적당한 곳에 받아서 실행하면 된다. 아래 링크로 들어가서 받을 수 있다.

[HTerm 웹사이트](http://www.der-hammer.info/terminal/)

실행은 그냥 아이콘을 더블 클릭하거나, 터미널로 들어가 압축파일을 푼 경로로 이동해서
```
./hterm
```
을 쳐서 실행할 수도 있다.

간혹 실행이 잘 안될때가 있는데, 터미널로 실행해서 에러메세지가 출력될 것이다. 자주 발생하는 에러 메세지에 대한 정리를 누군가 해놓았다. 

[HTerm 실행시 나올 수 있는 에러와 해결법](http://nancom.tistory.com/161)

실행이 정상적으로 된다면 다음과 같은 창이 나올 것이다.

![](http://i.imgur.com/VUJspMq.jpg)  

위 붉은 줄로 표시된 부분에서 연결된 Serial 포트와 Baudrate를 설정하면 된다.
NSH를 이용하기 위해서는 Baudrate를 57600으로 설정한다. 보통 USB to Serial 케이블로 연결시 ttyUSB0, ttyUSB1 로 연결하면 될 것이다.  

![](http://i.imgur.com/WFVi4zK.jpg)

개행과 관련된 설정을 좀 만져주어야 이쁘게 출력된 결과물을 볼 수 있다.  
Newline at 을 CR+LF 로 선택한다. 기본은 개행문자까지 포함하여 출력하도록 되어있을 것이다. 거실리다면 'Show newline characters'의 체크를 해재해주면 된다.  
보내는 쪽에서도 개행문자들을 포함해야 하므로 'Send to enter'를 CR-LF 로 설정한다. 
이 터미널은 Hex, Bin 등 다양한 형식으로 보낼 수 있도록 되어있다. 지금은 일반 터미널 쓰듯이 아스키 값을 사용할 것이므로 Ascii를 체크한다.

![](http://i.imgur.com/CXX0NtH.jpg)

그 후 적당히 테스트를 해보기 위해 'ps'명령어를 입력후 엔터를 쳐 보았다.
옆의 버튼을 눌러도 되지만 엔터를 쳐도 입력이 된다.

위 Received Data에 출력이 된다면 성공이다. 이상한 [K 같은 것이 같이 들어오는데, ArduPilot쪽 문서에 나와있는 이미지를 보아 원래 이런것인듯 하다. 