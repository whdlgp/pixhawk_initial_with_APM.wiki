# eclipse c/c++ 받기

www.eclipse.org  

위 사이트에 접속하여 자신의 환경에 맞는 eclipse c/c++ 을 다운로드 받는다.
필자는 mars 버전을 사용하므로 mars 버전의 c/c++ 을 다운받았다.

# eclipse에 ardupilot 프로젝트 불러오기

앞선 [[makefile을 이용하여 make 해보기]] 에서 소스를 정상적으로 받아 make까지 되는것을 확인하였을 것이다.

## 프로젝트 설정하기

1. Project Explorer 탭에서 import
2. Existing Code as Makefile Project 탭 선택후 Next
![](http://i.imgur.com/zzgxvr7.png)  
3. Browse... 탭으로 ardupilot 경로를 찾고 Cross ARM GCC 선택, Finish
![](http://i.imgur.com/jJv5X6c.png)  
4. 프로젝트에서 마우스 오른클릭 후 Properties
5. Resource 탭에서 만약 UTF8로 인코딩 설정이 안되있다면 변경해주자.
![](http://i.imgur.com/ReIU91v.png)
6. C/C++ Build 탭에서 Build directory를 교체한다.  
앞서 CLI에서 빌드를 진행해보았다면 이해가 되겠지만, Copter라면 디렉토리를 따로 ArduCopter로 이동해야 한다.
![](http://i.imgur.com/RbW3qOm.png)  
7. 혹시 모르니까 C/C++ Build -> Settings 탭도 한번 들어가주자.  
(이클립스 오류인지 가끔 세팅이 자동으로 안된다.)
8. 다 끝났다면 Apply를 누른 후 OK

## 코딩 컨벤션 맞추기

### 탭을 스페이스바로 처리하기

다음과 같은 순서로 진행한다.  
1. Windows  
2. Preferences  
3. General  
4. Editors  
5. Text Editors  

그 후 Insert spaces for tabs 에 채크를 한다.  
![](http://i.imgur.com/RAbTPqq.png)

이번엔 단축키로 한방에 포맷을 맞춰주는 Formatter를 수정할 것이다.

다음과 같은 순서로 진행한다.
1. Windows  
2. Preferences  
3. C/C++  
4. Code Style
5. Formatter

그 후 edit을 눌러 설정창을 띄운다. 
본인의 경우 Allman 스타일을 쓰지만, Ardupilot 쪽 문서에는 K&R을 기준으로 되어있기 때문에 K&R을 편집하도록 한다.

![](http://i.imgur.com/g3c2QNl.png)

Tab policy를 Spaces only로 설정한다. Profile name은 적당히 'K&R-edit' 정도로 바꿔 Apply, OK 해준다.
![](http://i.imgur.com/pzfWyTu.png)

## make 타겟 추가해주기

이전 문서를 보았다면 알겠지만, make 타겟에는 몇가지 규칙이 있다.  
본인이 사용할 규칙은 다음과 같다.  
* **make px4-v2**  
* **make px4-clean**  
* **make px4-v2-upload**  

eclipse 의 Make Target 탭에서 ardupilot 프로젝트 클릭 후, New Make Target 버튼을 눌러 준다.
![](http://i.imgur.com/8oAaOtB.png)

위의 타겟들을 Make Target 란에 입력해준다. Same As the target name 을 체크하면 이름도 알아서 같이 맞춰준다.  
![](http://i.imgur.com/rxvNew6.png)  
![](http://i.imgur.com/0tLNXTX.png)  

make 타겟 추가가 완료되었다면 적당히 하나씩 더블클릭 해보자. Console 탭에서 출력이 정상적으로 되면 완료다.  
![](http://i.imgur.com/0lA6Hak.png)