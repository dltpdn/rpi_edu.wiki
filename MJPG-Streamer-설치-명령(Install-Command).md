
[https://github.com/jacksonliam/mjpg-streamer](https://github.com/jacksonliam/mjpg-streamer)



***

수업 중 MJPG 관련 내용을 다룰때 강사의 안내에 따라 아래 내용을 복사/붙여 넣기 하여 사용하세요.

Copy and Paste the following commands according to your instructor.

* 의존 패키지 설치(Dependency packages)
   * `sudo apt-get update`
   * `sudo apt-get install libjpeg8-dev imagemagick libv4l-dev`

* 소스코드 다운로드(Download source codes)
  * `wget http://sourceforge.net/code-snapshots/svn/m/mj/mjpg-streamer/code/mjpg-streamer-code-182.zip`
  * `unzip mjpg-streamer-code-182.zip`
  * `cd mjpg-streamer-code-182/ mjpg-streamer`

* 패치적용(Apply patch)
  * `wget https://github.com/swkim01/RaspberryPiWithIOT/raw/master/ch7/input_uvc_patch`
  * `patch -p0 < input_uvc_patch`

* 빌드(Build)
  * `make USE_LIBV4L2=true clean all`
  * `sudo make DESTDIR=/usr install`

* 실행(Run)
  * `mjpg_streamer -i "input_uvc.so -d /dev/video0  -n -f 30 -r 1280x720" -o "output_http.so -n -w /usr/www"`
