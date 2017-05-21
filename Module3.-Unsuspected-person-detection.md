라즈베리파 카메라를 이용해서 이미지 프로세싱을 하고 저희의 알고리즘을 통하여 수상한 사람을 감지합니다.  

먼저 라즈베리파이에서 OpenCV 를 사용화기 위해선 다음과 같은 과정이 필요합니다.  


1. Installing  
라즈베리파이에 다음 OpenCV를 설치해야합니다.  
먼저 라즈베리파이에 설치된 기본 패키지들을 업데이트 합니다.  
```python  
sudo apt-get update   
sudo apt-get upgrade  
```
아래 목록은 OpenCV를 사용할 때 요구되는 패키지 입니다.
>build-essential  
>cmake  
>pkg-config  
>libjpeg-dev  
>libtiff5-dev  
>libjasper-dev  
>libpng12-dev  
>libavcodec-dev  
>libavformat-dev  
>libswscale-dev  
>libv4l-dev  
>libxvidcore-dev  
>libx264-dev  
>libgtk2.0-dev  
>libatlas-base-dev  
>gfortran  
>python2.7-dev  
>python3-dev  

```sudo apt-get install {패키지명}```으로 설치합니다.  


이제 OpenCV를 다운받고 알집을 해제합니다.
```
wget -O openCV2.4.9.zip http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/opencv 2.4.9.zip/download
unzip openCV-2.4.9.zip  
```  

만약 unzip패키지가 없다면 ```sudo apt-get install unzip``` 를 통해 설치합니다.

---
이제 압축을 해제한 폴더로 들어가서 다음과 같은 과정을 거칩니다.

``` 
cd openCV-2.4.9
cmake .
make -j4
```   
cmake가 시스템에 설치된 패키지들을 확인하여 빌드를 위한 Makefile을 자동으로 생성합니다.  
그다음 make -j4를 통해서 빌드를 수행합니다.  
보통 oepncv 빌드시간은 매우 오래 걸립니다.