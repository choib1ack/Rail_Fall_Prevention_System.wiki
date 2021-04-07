# Environment

선로 추락 방지 시스템의 환경설정과 사용 가이드라인 및 사용한 API.

<h4>Contents</h4>

* [Installation Setting](#setting)
* [Execute Guideline](#installation)
* [Libraries](#libraries)
* [API](#api)

<a name="setting"></a>
Installation Setting
-----------------

> <h4>Object Detection</h4>

* Python (version 3.6)
* YOLOv4
* CUDA (version 4.4)
* Ubuntu (or other Linux OS)
* Jetson Nano

![machine_first](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/machine1.png)

* Nano Module

![machine_second](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/machine2.png)

* Webcam
* Keyboard
* Mouse
* Audio device

> <h4>APP</h4>

* Android (Plugin Version 4.0.2)
* Gradle (version 6.1.1)

<a name="installation"></a>
Execution Guideline
----------------
* 학습된 YOLOv4 모델을 TensorRT엔진으로 변환
1. **학습된 YOLOv3/YOLOv4 COCO 모델을 다운로드 한 후 ONNX 모델로 변환한 뒤 TensorRT엔진으로 변환** 

(YOLOv4-416을 사용한 예)

```shell
$ cd $ (HOME)/Detection/yolo
$ ./download_yolo.sh
$ python3 yolo_to_onnx.py -m yolov4-416
$ python3 onnx_to_tensorrt.py -m yolov4-416
```

2. **이미지 (dog.jpg)를 이용해 TensorRT "yolov4-416"엔진을 테스트**
 ```shell
$ cd $ (HOME)/Detection
$ wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/dog.jpg -O
$ (HOME)/Pictures/dog.jpg
$ python3 trt_yolo_test.py --image $(HOME/Pictures/dog.jpg -m yolov4-416
```
* ROI 지정 방법

1. **시작**

```shell
$ cd [Repository path] python3 trt_yolo.py -web 0 -m yolov4-416
```

2. **유저 매뉴얼 확인**: line detection프로그램을 실행시키면 매뉴얼 화면이 나옵니다.

3. **화면을 멈춘 후 라인 선택**

    3-1. 스페이스 바를 누르면 화면이 멈춤니다.
    
    3-2. 백스페이스 키를 누르면서 라인 감지 범위를 조정합니다.

    3-3. 원하는 라인을 클릭해서 선택합니다. (클릭한 마우스 포인터에서 가장 가까운 라인이 선택됩니다.)

4. **마진을 정하고 ROI를 얻습니다.**

    4-1. 마우스 오른쪽 버튼을 클릭하여 마진값을 설정하는 창을 불러옵니다.

    4-2. 마진값을 설정합니다.

    4-3. 엔터 키를 누르고 확인버튼을 눌러 최종적으로 설정합니다.

* 앱 사용 방법 (기능)
1. **홈**: 실시간 위험 알림 현황 표시 (전체), 처리 상태 확인 및 변경

![app_first](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app1.png)

2. **플랫폼 별 위험 내역 확인** (즐겨찾기 기능)

![app_second](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app2.png)

3. **기타 설정**: 내 정보, 버전 정보 확인, 알림 설정, 서버 IP 설정

![app_third](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app3.png)

* 알림 전송 프로세스
1. 서버 실행
2. [소켓 서버 실행](#app_api1)
3. [클라이언트 연결 대기](#app_api2)
4. 앱에서 클라이언트 소켓 생성 및 연결 요청

![app_fourth](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app4.jpg)

5. [위험 감지 시 파이어베이스 서버에 위험 정보 저장](#app_api3)
6. [동시에 연결된 모든 클라이언트에게 알림 전송](#app_api4)
7. 앱에서 푸시알림 및 위험 정보 확인 (위치, 날짜, 이미지 등의 데이터를 푸시)

<a name="libraries"></a>
Libraries
--------------------

사용 라이브러리

<h4>Contents</h4>

> Object Detection
* OpenCV (version 3.6.4)
* NumPy (version 1.15.1)
* Tkinter (version 8.6)
* protobuf (version 3.8.0)
* pycuda (version 2017.1.1)
* TensorRT (version 7.1.3)
* onnx (version 1.4.1)
* Firebase

> APP 
* socket
* os

<a name="api"></a>
API
---------------
> Object Detection

* camera.py: **Camera class** - 비디오 소스에서 이미지들을 읽어옵니다.
1. Image (jpg, png, etc) file, repeating indetinitely
```shell
python3 trt yolo.py --image ./dog.jpg -m yolov4-416
```
2. Video file
```shell
python3 trt yolo.py --video ./traffic.mp4 -m yolov4-416
```
3. RTSP (IP CAM)
```shell
python3 trt yolo.py --rtsp rtsp://admin:12345@192.168.1.1/live.sdp -m yolov4-416
```
4. USB webcam
```shell
python3 trt yolo.py --usb 0 -m yolov4-416
```
5. Jetson onboard camera
```shell
python3 trt yolo.py --onboard 0 -m yolov4-416
```
(# 추가적으로, --width, --height를 추가하여 이미지의 너비, 높이를 특정할 수 있고, --do_resize를 사용하여 이미지나 비디오의 크기를 재조정 할 수 있습니다.)

* yolo_with_plugins.py:

    **TrtYOLO class** - 최적화된 YOLO모델을 통해 TRT YOLO 객체 탐지기를 생성합니다.

    **detect function** - 입력한 사진에서 오브젝트를 탐색하는 함수입니다.
    * Arguments

        img: 카메라에서 캡쳐한 이미지

        conf_th: detection threshold

    * Returns

        boxes: 탐색된 object들의 좌표

        scores: 탐색된 object들의 추론 성능

        classes: 탐색된 object들의 class(이름)

* visualization.py: **BBoxVisualization class** - bounding boxes를 구현합니다.
    * Arguments

        cls_dict: 클래스 아이디를 이름으로 변환하는 dictionary

* trt_yolo.py: **load_and_detect function** - 카메라에서 지속적으로 이미지를 캡쳐하고 객체 감지를 수행합니다.
    * Arguments

        cam: 카메라 인스턴스 (video source)
        
        trt_yolo: the TRT YOLO object detector 인스턴스

        conf_th: confidence/score threshold for object detection

        vis: for visualization

* data_upload.py

    **Upload class** - 선로 내부에 사람이 detection되었을 때의 상황을 firebase cloud storage에 올리기 위한 클래스 입니다.

    **uploadDangerData function** - 위험 상황의 현장 사진을 스토리지에 업로드합니다.
    * Arguments

        img: 현장사진

        filepath: 저장된 directory의 절대 경로

        filetype: 이미지 확장자

        location: 현장 위치

        date: 날짜

        state: 사건 처리 상태

* networking.py: 
    **Server class** - 선로 내부에 사람이 detection되었을 때의 상황을 직원들의 앱으로 직접 알림을 주기 위한 클래스 입니다.

    **sendNotification function** - 위험 상황의 현장 상황을 직원들의 앱으로 알림을 줍니다.
    * Arguments
    
        fb: firebase cloud storage instance

        img: 현장 사진

* notification.py: 
    **first_notification function** - 플랫폼 내에 사람들의 발이 선로 경계선에 맞닿으면 스피커로 경고한다.
    * Arguments
  
        point: 두 직선 좌표 리스트

        cp: detection된 사람의 발 좌표

    * Returns
    
        noti: 경고 여부

    **second_notification function** - 사람이 선로 내부에 떨어졌는지 파악합니다

    * Arguments

        point: 두 직선 좌표 리스트
       
        cp: detection된 사람의 발 좌표

    * Returns: 추락 여부

출처: <https://github.com/jkjung-avt/tensorrt_demos>

* Line detection 실행 예제코드

    1. Import line_api.py
    ```python
    import line_api
    ```
    2. load your video (webcam or local file)
    ```python
    # 1. video from webcam
    cam = cv2.VideoCapure(0, cv2.CAP_DSHOW)
    # 2. video from local file
    cam = cv2.VideoCapture("demo.mp4")
    
    test = line_api.Detection()
    test.line_detection(cam)
    ```
    3. start line detection

* UI 세팅: **Tk 모듈 사용**

* Line Detection

    1. Gray Scale로 이미지 전환
    ```python
    gray = cv2.cvtColor(self.frame, cv2.COLOR_BGR2GRAY)
    ```

    2. Canny 엣지 탐색
    ```python
    canny = cv2.Canny(gray, self.param_val, self.param_val * 3)
    ```

    3. Hough Transfer
    ```python
    lines = cv2.HoughLines(canny, 1, np.pi / 180, 150)
    ```

* 라인 선택 및 직선 검출

    1. 클릭한 좌표에서 가장 가까운 직선을 검출
    ```python
    for i in range(len(self.x1_points)):
        if(distance > self.dist(x, y, self.x1_points[i], self.y1_points[i], self.x2_points[i], self.y2_points[i])):
            distance = self.dist(x, y, self.x1_points[i], self.y1_points[i], self.x2_points[i], self.y2_points[i])
            index = i
    ```

    2. 직선 교차 확인
    ```python
    if self.is_cross_pt(self.now_point[0][0], self.now_point[0][1], self.now_point[1][0], self.now_point[1][1],
        self.now_point[2][0], self.now_point[2][1], self.now_point[3][0], self.now_point[3][1]
    ```
* ROI에서 새로운 포인트 검출

```python
def get_newpt(self):
```

* 마진 설정과 ROI 검출
```python
# Set margin
def draw_margin_line(self):
    ...
```
```python
# Get ROI
def make_roi(self):
    ...
```

> APP
#### 소켓(서버)
* networking.py

<a name="app_api1"></a>
소켓 서버 실행함수
```python
def runServer(self):
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

    server_socket.bind(('', 9999))
    server_socket.listen(10)
    print("Server Start ...")

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    s.connect(('8.8.8.8', 0))
    ip = s.getsocketname()[0]
    print(ip)

    try:
        if not os.path.exists(directory):
            os.makedirs(directory)
    except OSError:
        print('Error: Creating directory. ' + directory)
        raise
```

<a name="app_api2"></a>
클라이언트 연결 대기
```python
try:
    while True:
        print("\n[Main Thread] Listening ... ")
        client_socket, addr = server_socket.accept()
        print('[Main Thread]', addr, 'Accepting')
        addClientList(self.client_list, client_socket)
        print('[Client Thread]', addr)

except:
    print("run server error")
finally:
    server_socket.close()
```

<a name="app_api3"></a>
파이어베이스 서버에 위험 정보 저장 함수
```python
def uploadDangerData(self, img, filepath, filetype, location, datetime, state):
 ...
```

클라이언트 목록 추가 함수
```python
def addClientList(client_list, client):
 ...
```

연결 종료 클라이언트 목록 삭제 함수
```python
def removeClientList(client_list, client):
 ...
```

<a name="app_api4"></a>
연결된 모든 클라이언트에 알림을 전송하는 코드
```python
for client_socket in self.client_list:
    infodata = (str(filesize) + "@" + location + "@" + data + "@" + filepath).encode()
    len_infodata = len(infodata)
    client_socket.send(str(len_infodata).encode())
    client_socket.send(infodata)

    with open(filepath, "rb") as f:
         bytes_read = f.read(filesize)
         client_socket.sendall(bytes_read)
         print(bytes_read)
```

#### 소켓(클라이언트)

앱에서 백그라운드 서비스를 실행하고 데이터 수신 대기 후, 수신한 byte데이터를 파싱하여 위치, 날짜, 이미지등의 데이터를 푸시 알림

```java
int filesize;
byte[] tmp = new byte[2];
input.read(tmp, 0, tmp.length);
int info_data_len = Integer.parseInt(new String(tmp));

byte[] info_data = new byte[info_data_len];
input.read(info_data, 0, info_data.length);

String info = new String(info_data);

final String[] infolist = info.split("@");
filesize = Integer.parseInt(infolist[0]);
Log.d(TAG, "filesize ----> " + filesize);

byte[] image_data = new byte[filesize];
byte[] buffer = new byte[1024];
int img_offset = 0;

while (true) {
    //      Log.d(TAG, "inputstream available ----> " + input.available() + " ");
    int bytes_read = input.read(buffer, 0, buffer.length); // 버퍼만큼 바이트 데이터 수신, 데이터는 버퍼 안에 있고, 사이즈 리턴
    System.arraycopy(buffer, 0, image_data, img_offset, bytes_read);

    img_offset += bytes_read;
    //      Log.d(TAG, "img_offset ----> " + img_offset + " ");
    if (img_offset >= filesize) {
    break;
        }
    }

    // 비트맵 이미지 imageView로 설정
    final Bitmap bm = byteToBitmap(image_data);

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
    // 알림 생성
    Log.e(TAG, "알림 생성!");
    createNotification(infolist[1], infolist[2], bm, infolist[3]); // location, datetime, image name
    }
```