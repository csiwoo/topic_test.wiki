### 1. NTP(Network Time Protocol) 설정
    sudo apt-get install crony
    sudo ntpupdate ntp.ubuntu.com

### 1. Locale 설정 (라즈베리 파이에서 설치시)
    sudo update-locale LANG=C LANGUAGE=C LC_ALL=C LC_MESSAGES=POSIX

### 2. 소스리스트 추가
    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'

### 3. 키 설정
    wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -

### 4. 패키지 인덱스 업데이트
    sudo apt-get update
    sudo apt-get upgrade

### 5. ROS indigo 설치
* Desktop에서 설치 시
    
    
      sudo apt-get install ros-indigo-desktop-full
      sudo apt-get install dos-indigo-rqt-*

* 라즈베리파이에서 설치 시


      sudo apt-get install ros-indigo-ros-base