# ubuntu 서버에 play framework 설치 #

**1.전제조건**
 
play framework를 설치하기 위해선 1.8 이상 버전의 자바가 필요한다.
 java -version으로 버전을 확인해준다.
 

```
hdb@wonju05:~$ java -version
openjdk version "1.8.0_91"
OpenJDK Runtime Environment (build 1.8.0_91-8u91-b14-3ubuntu1~16.04.1-b14)
OpenJDK 64-Bit Server VM (build 25.91-b14, mixed mode)

```
만약 java가 없다면 jdk를 깔아준다.


**2.install play framework**

터미널창에 다음을 입력한다.

```
wget https://downloads.typesafe.com/typesafe-activator/1.3.10/typesafe-activator-1.3.10.zip
unzip typesafe-activator-1.3.10.zip
```


**3.환경변수 등록**

zip파일을 풀었다면 환경변수에 등록해준다.

```
cd activator-dist-1.3.10/
pwd (출력된 경로를 복사한다.)
cd
vi .bashrc
(마지막 줄로 간다)
export PATH=$PATH:/home/hdb/1/activator-dist-1.3.10/bin
```
위와같이 export PATH=$PATH:경로로 작성한다.

현재 로그인상태에서는 적용이 되지 않기 때문에 터미널 창에 다음과 같이 입력해준다.

```
export PATH=$PATH:/home/hdb/1/activator-dist-1.3.10/bin
```

**4.프로젝트 생성**

터미널창에 다음과 같이 입력한다. (sample_scala_project라는 프로젝트 생성)

```
activator new

Fetching the latest list of templates...

Browse the list of templates: http://lightbend.com/activator/templates
Choose from these featured templates or enter a template name:
  1) minimal-akka-java-seed
  2) minimal-akka-scala-seed
  3) minimal-java
  4) minimal-scala
  5) play-java
  6) play-scala
(hit tab to see a list of all templates)
> 6
Enter a name for your application (just press enter for 'play-scala')
> sample_scala_project

```
ls를 통해 현재 디렉터리의 리스트를 출력해보면 sample_scala_project가 생성된 것을 볼 수 있다.

**5.프로젝트 실행**

다음과 같이 입력한다.

```
cd sample_scala_project/
activator run
.
.
.
(Server started, use Ctrl+D to stop and go back to the console...)
```
서버가 시작되면 웹브라우저를 통해서 아이피를 입력하여 접속한다.
 -> 121.134.178.250:9000 입력
