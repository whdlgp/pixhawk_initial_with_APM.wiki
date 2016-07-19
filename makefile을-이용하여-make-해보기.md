# MakeFile 타겟

Pixhawk와 관련된 make 타겟 리스트는 다음과 같다.

* **make px4**  
px4 와 Pixhawk 펌웨어를 둘다 빌드 한다.
* **make px4-v2**  
Pixhawk 펌웨어만 빌드한다.
* **make px4-v2-hexa**(또는 octa, tri, heli가 될 수 있다)  
비행타입을 정하는데, quad타입을 사용한다면 따로 사용할 필요는 없다.
* **make clean**  
ardupilot 빌드 결과물들을 싹다 날려버린다.
* **make px4-clean**  
px4, pixhawk 관련 빌드 결과물만 날려버린다. 
* **make px4-v2-upload**  
pixhawk 펌웨어를 빌드하고 업로드 동작까지 수행한다.

pixhawk만 사용한다면  
* **make px4-v2**  
* **make px4-clean**  경
* **make px4-v2-upload**  
이 3가지만 알아도 충분해보인다.  

## 컴파일 환경 준비하기

### 권한 변경

```
sudo usermod -a -G dialout $USER
```

### gcc 컴파일러 구하기
Pixhawk 펌웨어는 간혹 gcc 버전에 따라 컴파일러에서 컴파일이 안되는 경우가 있다.
이 경우 Pixhawk 측에서 준비한 gcc 버전을 이용해야 한다.

[gcc 링크](http://firmware.ardupilot.org/Tools/PX4-tools/)

### gcc 컴파일러 설정하기
필자의 경우 ubuntu쪽 버전이 구버전이라 컴파일이 제대로 진행이 안됬는데, 해당 컴파일러로 gcc를 교체하여 해결을 봤다.  
해당 압축파일의 압축을 풀고 적당한 경로에 넣어두자.  
필자의 경우 /home/사용자이름/bin/gcc-arm-none-eabi-버전명등등/bin 과 같은 디렉토리를 가지도록 하였다.  

그 후 ~/ 로 이동하여 .bashrc 파일(zsh 유저라면 .zshrc)에 사용자 설정용 공간에 다음을 추가하자.  

```
export PATH=$PATH:/home/사용자이름/bin/gcc-arm-none-eabi-버전명등등/bin
```  

~~(저거 그대로 쓰란다고 진짜 '사용자이름' 같은부분을 그대로 쓰면 안된다 ㅡㅡ;)~~

다음은 옵션같은 건데, 안해도 컴파일은 되지만 컴파일 속도가 안나온다.  
~~(잠깐 깊은 빡침을 느꼈을 때 clean 후 전부 제 빌드,,,)~~  
일단 /usr/lib/ccache 디렉토리로 이동하여 다음 파일이 있는지 확인한다.

```
arm-none-eabi-g++
arm-none-eabi-gcc
```

만약 만들지도 않았는데 있다면 이전 버전 gcc 컴파일러를 설치하면서 생긴 놈들이다.  
새로 만들것이기 때문에 지워주자.

그 후 다음과 같은 명령어를 입력해서 ccashe 파일을 만들어주자.

```
sudo ln -s /usr/bin/ccache arm-none-eabi-g++
sudo ln -s /usr/bin/ccache arm-none-eabi-gcc
```

## 타겟을 이용해 빌드하기

기체 타입에 따라 소스의 위치가 다른데, Copter 타입이라면 ardupilot/ArduCopter 디렉토리로 들어간다.
그 후 다음 Pixhawk의 펌웨어를 빌드하기 위해 다음과 같은 명령어를 입력한다.

```
make px4-v2
```

업로드는 같은 위치에서 

```
make px4-v2-upload 
```

를 입력할 경우 업로드 과정 까지 진행한다.  
업로드가 진행되면 다음과 같은 바 그래프가 터미널에 출력된다.~~(머,,머싯어,,,나도 빌드시스템 이렇게 만들었으면 조켓,,)~~
```
Erase  : [====================] 100.0%
Program: [====================] 100.0%
Verify : [====================] 100.0%
Rebooting.
```