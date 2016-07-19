#ArduPilot 오픈소스 위치  

ArduPilot의 오픈소스는 github에서 버전관리를 하고있으며 다양한 보드에 대응하기 위해 이런저런 장치를 만들어 놨다.  
AVR 기반의 APM2.x 버전 이후 부터 Pixhawk 와 같은 하드웨어를 이용하게 되면서 AVR 기반 프로젝트는 아예 브렌치로 나눠버렸다.  
때문에 AVR기반 보드로 이용시에는 해당 부분을 받아줘야 한다.  

본인의 경우 지급받은 Pixhawk 보드가 한 대 있기 때문에 이를 이용하였다.

github에 위치한 ArduPilot 오픈소스  
[ArduPilot](https://github.com/ArduPilot/ardupilot.git)  

## CLI 환경에서 받기

### 소스 clone 하기

일단 ardupilot 소스를 받기 적절한 폴더에서 git 명령어를 실행한다

```
git clone https://github.com/ArduPilot/ardupilot.git
```

clone 이 끝나면 ardupilot이라는 폴더가 생기는데, 본인은 workspace_mars 라는 폴더에 clone 했다.  
(참고로 mars는 eclipse 버전 이름이다.)
```
</workspace_mars/ardupilot/    
▸ AntennaTracker/                                                                                                                                                                  
▸ APMrover2/  
▸ ArduCopter/  
▸ ArduPlane/  
▸ benchmarks/  
▸ Build.ArduCopter/  
▸ docs/  
▸ libraries/  
▸ mk/  
▸ modules/  
▸ tests/  
▸ Tools/  
  BUILD.md  
  COPYING.txt  
  Doxyfile.in  
  eclipse.cproject  
  eclipse.project  
  Makefile  
  Makefile.waf  
  module.mk  
  README.md  
  reformat.sh*  
  uncrustify_cpp.cfg  
  uncrustify_headers.cfg  
  Vagrantfile  
  wscript  
~                             
```

clone 이 정상적으로 되었다면 대략 위와 같은 디렉토리/파일 구조를 볼 수 있을 것이다.

### 미리 만들어진 쉘 스크립트 실행하기

ardupilot/Tools/scripts 를 확인하면 몇개의 쉘 스크립트 파일을 볼 수 있을 것이다.  
이중 install_prereqs-ubuntu.sh 나 install_prereqs-arch.sh 라는 스크립트가 있는데, 사용하는 운영체제에 따라 초기 설정 들을 스크립트로 만들어둔 것이다. 데비안 계열이라면 ubuntu 스크립트를 사용하면 될 것 같다.  
(본인은 ubuntu trusty 버전을 사용하고 있기 때문에,,,)  

```
ardupilot/Tools/scripts/install-prereqs-ubuntu.sh -y
```

하다가 명령어 부분에서 에러가 나거나 할 경우 ardupilot 폴더로 들어가 다음 명령어를 한번씩 실행해주고 다시 반복해보자.  
```
git submodule init  
git submodule update  
```

그 후 설정된 것들을 한번 씩 불러주자.
```
. ~/.profile
```

```
주의(또는 확인바람)
위 과정이 bash 에서만 유효한 것인지, zsh에서도 사용 가능한 것인지 스크립트를 잘 보지 않아 확신이 서진 않는다.
본인은 zsh를 사용하고 있지만, zsh에서 문제가 발생한다면 구글링으로 열심히 찾아보자 ㅡㅡ;
```

