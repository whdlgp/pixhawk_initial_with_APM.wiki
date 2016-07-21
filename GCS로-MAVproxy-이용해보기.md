# 우분투 환경에서 GCS(Ground Control System)이용하기

~~(맨 처음에는 GCS라는 용어를 몰라서 왜 쓰는지 몰랐다고 한다.)~~


## GCS 선택

APM의 경우 크게 다음 3가지를 이용한다고 한다.

1. Mission Planner
2. APM Planner
3. MAVProxy

필자가 필요로 하는 GCS의 기능은 다음과 같다.
  
1. GCS의 기본이라 할 수 있는 기능들
2. 터미널
3. Pixhawk의 NSH 이용 가능
 
윈도우즈 환경이라면 대부분 Mission Planner 를 사용할 것이다. GUI이고, 터미널에 펌웨어 업로드 기능까지 왠만한 기능은 다 있기 때문이다.  
필자도 Mission Planner를 사용하고 싶었지만 우분투 환경에서 사용하기 어려웠고, 두번째로 고려한 것이 APM Planner.  
APM Planner의 경우 외관상 Mission Planner와 거의 비슷하다. GUI에 쓰기편해야 할 것이지만,,, 일단 설치하는 것부터 각종 의존성 문제에, 'apt-get -f install' 로 의존성이 해결되지도 않았으며, 결국 직접 qt5.7.0 버전을 설치해서 qmake로 프로젝트를 빌드하였다. 문제는 여기서부터인데, 일단 터미널이 없고(,,,) 각종 정보를 보기 위한 GUI부분의 그래픽이 심하게 깨지면서, NSH도 이용할 수 없었다.  
결국 고른것이 MAVProxy GCS로 CLI 기반에 터미널로 이용 가능했으며 NSH도 사용할 수 있었다. 다만 CLI라서 명령어를 일일이 숙지하고 있어야 하며 그다지 보기에 이쁘지도 않다(이뻐야 할맛이 나는데,,,). 어쨋든 기능상으로는 충분했기에 MAVProxy로 가기로 했다.

## MAVProxy 설치하기 

MAVProxy는 Python 2.7을 사용해야 한다. 오류가 발생하는 경우 대부분이 Python 관련 오류인데, 버전과 필요한 패키지를 꼭 확인하자.
일단 다음과 같은 명령어를 이용하여 관련 Python 패키지를 설치하도록 하자.

```
sudo apt-get install python-dev python-opencv python-wxgtk2.8 python-pip python-matplotlib python-pygame python-lxml
```
```
python-wxgtk2.8 패키지 대신 python-wxgtk3.0을 설치할 수도 있다. 필자의 경우 후자는 패키지를 찾을 수 없어 전자를 이용하였다.
``` 

pip를 이용하여 MAVProxy를 설치한다.

```
pip install MAVProxy
```

간혹 다음 PATH를 추가로 적용해줘야 하는 경우가 있다. 홈 디렉토리에 있는 .bashrc(zsh사용자는 ./zshrc)에 다음과 같은 PATH를 추가해 주자.

```
export PATH=$PATH:$HOME/.local/bin
```

이 문서 이전의 작업을 진행한 후라면 권한 문제는 없겠지만, 만약 권한문제가 발생한다면 다음 명령어를 써주자.

```
sudo adduser 사용자이름 dialout
```

이미 권한을 가지고 있다면 dialout 그룹에 이미 속해있다고 출력이 나올 것이다.

## 추가로 발생했던 문제  

필자의 경우 후에 MAVProxy 모듈을 불러오면서 Python과 OpenCV 관련 부분에서 문제가 발생했다.  
OpenCV를 어떻게 해서 세로 설치하고, apt-get update , apt-get upgrade 로 한번 해주고 재부팅도 해보고 하니 어느순간엔가 오류가 없어져있었다.(?)

## MAVProxy 간단 태스트 해보기

MAVProxy의 경우 Pixhawk와 연결된 Serial 포트를 자동으로 잡아주는 기능이 있다. 때문에 한개의 Pixhawk만 사용한다면 왠만해서는 자동으로 Pixhawk를 잡아준다. 만약 자동적으로 잡아주지 않거나 Serial 포트를 직접 지정하고 싶다면 다음과 같이 이용하면 된다.

```
mavproxy.py --master=/dev/ttyUSB0 
```

이때 mavproxy.py는 MAVProxy를 실행시키기 위한 Python 스크립트 이며, --master는 Serial포트 또는 IP 주소를 직접 지정하기 위한 Startup Option이다.  

자동으로 잘 잡아준다면 딱히 필요한 명령어는 아니다.

Ardupilot 쪽 문서에서 잘 정리되어 있었기 때문에, 그쪽에 있던 예를 몇가지 추가하면

```
mavproxy.py --master=/dev/ttyUSB0 --baudrate=57600 
```
--boudrate 를 이용하여 보레이트 까지 직접 설정할 수도 있는데, 역시 자동으로 잘 잡힌다면 쓸일이 없다.

```
mavproxy.py --master=192.168.1.1:14550
```
이는 IP 주소와 포트번호를 이용하는 방법인데, 본인의 경우 아직 써본적은 없다.

```
mavproxy.py --speech --console --map --quadcopter
```

--speech는 택스트를 읽어주는 tts 같은 녀석인것 같은데, 필자는 사용해 본적은 없다.  

--console은 gui로 MAVLink응답을 콘솔창으로 띄워주는 기능인데, 다음 이미지를 보면 대충 뭔소린지 알 것이다.  
~~(요즘 사람들은 그냥 아이콘이 안나오면 CUI,,,)~~  
![](http://i.imgur.com/CgecgJN.png)  

--map은 말 그대로 지도를 띄워준다.  
![](http://i.imgur.com/0tNV7rJ.png)  

--quadcopter 그냥 quad 형태를 쓰겠다는 옵션이다. 다른 tricopter 같은게 있는지 찾아봤는데, 딱히 없는 것 같다.

일단 여기까지 별 탈 없이 잘 실행이 되었다면 기본적인 태스트는 끝난 샘이다.