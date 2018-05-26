들어가기 전에.

이 책은 마이크로소프트 Windows 10을 기본 환경으로 하여 작성되었습니다.
Windows 10 이전에 출시된 버전들에서는 이 책과 설정과정이 다를수 있습니다.

이 문서에서는 Windows 8 에서의 Oracle JDK 설정과정을 추가적으로 설명을 드립니다.

이 책의 52페이지에서 서술한 바와같이, Oracle JDK를 설치하지 않아도 이미 안드로이드 스튜디오 내에 JDK가 탑재되어 있기 때문에 책에 있는 예제들을 안드로이드 스튜디오로 동작하는데에는 아무 지장이 없습니다.

2018년 5월 26일 저자. 임규민, 박헌우.
***



63페이지 그림 6과 같이 [새로 만들기] 를 클릭하면

[![image11.png](https://s26.postimg.cc/cspnv78gp/image11.png)](https://postimg.cc/image/ao5au46tx/)

책의 63페이지 그림 7과 달리 Windows 8에서는 [디렉터리 찾아보기] 버튼이 존재하지 않는다. 그렇기 때문에 직접 윈도우즈 탐색기에 주소를 복사/붙여넣기 해야한다.

[![image14.png](https://s26.postimg.cc/p7cfvictl/image14.png)](https://postimg.cc/image/3xotknwit/)

64비트 버전의 JDK는 C드라이브의 Program Files > JAVA 폴더 안의  jdk(다운받은 버전) 폴더에 존재한다.  아래 창의 주소를 복사한 후 [새 시스템 변수] 에 붙여넣는다. 

[![image10.png](https://s26.postimg.cc/di8g7kgq1/image10.png)](https://postimg.cc/image/6f0krybad/)

[![image9.png](https://s26.postimg.cc/86tjmtkcp/image9.png)](https://postimg.cc/image/6f0krx0zp/)

64~65페이지의 Path 편집도 마찬가지다.  책의 65페이지에 나온 창과 Windows 8에서는 모양이 다르게 나온다. 64페이지 9번 그림과 같이 Path를 선택한 후 [편집] 버튼을 클릭하면

[![image4.png](https://s26.postimg.cc/hrd69pheh/image4.png)](https://postimg.cc/image/uviqme9g5/)

아래와 같이 65페이지와 다른 모양의 시스템 변수 편집 창이 나타난다.  Windows 8에서는 이 창의 변수 값 부분의 맨 끝까지 간 후, 문장의 맨 마지막에  %JAVA_HOME%bin을 입력해 주면 된다.

[![image13.png](https://s26.postimg.cc/nsav6sr61/image13.png)](https://postimg.cc/image/9lv4bkgat/)

[![image12.png](https://s26.postimg.cc/nsav6sjg9/image12.png)](https://postimg.cc/image/b0wp0a9o5/)

이후 66페이지부터는 책과 같이 진행하면 된다.




