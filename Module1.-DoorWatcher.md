-- 라즈베리파이 카메라를 이용해서 현관문앞에 설치된 카메라가 움직임을 감지하고 이미지 프로세싱과 알고리즘이 합쳐져서 수상한 사람을 감지합니다. 이때 사용자에게 Push Message를 날리게 되고 유저가 스마트폰을 켜면 카메라가 보고있는 장면을 스트리밍 할 수 있습니다.  

Module_1 폴터에 안드로이드 코드, Python File, Php File 총 3개의 분류로 있습니다.

최초에 라즈베리파이에서 doorWatcher.py 를 실행합니다. 이 파일을 실행하게되면 라즈베리파이 자체적으로 웹서버를 열게됩니다.  
카메라에서 찍는 장면을 자체적으로 연 웹서버에 index.html 을 띄우고 여기에 이미지를 계속 바꿔주는 식으로 웹을 통한 스트리밍을 제공합니다.
웹의 접근은  [라즈베리 파이 IP주소]:5000으로 합니다. 이때 외부망에서 라즈베리파이에 접근하기위해선 라즈베리파이에 연결된 인터넷의 IP address를 외부망에서 접속할 수 있게 설정해 놓습니다. 이 설정방법은 아래 URL을 참고합니다.  
http://studyforus.tistory.com/27   

Android project에 들어가서 StreamingActivity.java를 엽니다.  
![](http://pesang72.cafe24.com/img/ipad.png)  
위 부분에 IP Address를 자신의 라즈베리파이 IP Address로 변경합니다.  
이로써 유저는 스마트폰을 켜는것만으로 라즈베리파이가 보고있는 화면을 스트리밍할 수 있습니다.  

그리고 라즈베리파이 카메라는 화면의 상황을 실시간으로 이미지 스트리밍을 하고 있습니다.  
만약 기존의 화면에서 움직임이 발견되면 저희의 알고리즘이 실행되고 특정 조건이 맞춰지면 수상한 사람인지를 감지합니다.  
여기서 서버를 가지고 있다면 GCMSender.php , GCMPushMessage.php 을 서버에 업로드 합니다.  
GCMSender.php 안에서  $devices = array()의 ()안에 자신의 안드로이드 토큰번호를 넣어 놓습니다.  
그 후에 DoorWatcher.py 안에서  
 urllib2.urlopen("http://pesang72.cafe24.com/push/GCMSender.php").read()  
이 코드의 주석을 해제하면 감지되었을때 유저의 스마트폰에 PushMessage를 전송하게 됩니다.  
이로써 집앞의 상황을 매번 보고있지 않아도 메시지를 받음으로서 확인할 수 있습니다.   

