# Environment

Setting and guidelines for rail fall prevention system and API used.

<h4>Contents</h4>

* [Setting](#setting)
* [Installation](#installation)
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

* Nano Modules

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
* Convert learned YOLOv4 model to TensorRT engine
1. **Download the learned YOLOv3/YOLOv4 COCO model, convert it to ONNX model, and convert it to TensorRT engine** 

(Example with YOLOv4-416)

```shell
$ cd $ (HOME)/Detection/yolo
$ ./download_yolo.sh
$ python3 yolo_to_onnx.py -m yolov4-416
$ python3 onnx_to_tensorrt.py -m yolov4-416
```

2. **Test TensorRT "yolo-416" engine using image (dog.jpg)**
 ```shell
$ cd $ (HOME)/Detection
$ wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/dog.jpg -O
$ (HOME)/Pictures/dog.jpg
$ python3 trt_yolo_test.py --image $(HOME/Pictures/dog.jpg -m yolov4-416
```
* Set ROI

1. **Start**

```shell
$ cd [Repository path] python3 trt_yolo.py -web 0 -m yolov4-416
```

2. **Check user manual**: When you run the line detection program, the manual screen appears.

3. **Stop the screen and select a line**

    3-1. Pressing the space bar stops the screen.
    
    3-2. Press the Backspace key to adjust the line detection range.

    3-3. Click to select the desired line. (The line closest to the mouse pointer you clicked is selected.)

4. **Set margins and gete ROI.**

    4-1. Right-click to bring up a window that sets the margin value.

    4-2. Set margin value.

    4-3. Press the Enter key and press the OK button to finally set it up.

* How to use the app (Function)
1. **Home screen**: Real-time rist alert status display (entire), check and change processing status

![app_first](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app1.png)

2. **Check risk history by platform** (Favorite Features)

![app_second](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app2.png)

3. **Other Settings**: My info, Verification of Version Information, Alert Settings, Server IP Settings

![app_third](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app3.png)

* Process for sending alerts
1. Run Server
2. [Run Socket Server](#app_api1)
3. [Waiting  for client connections](#app_api2)
4. App requests client socket creation and connection

![app_fourth](https://github.com/JunHeon-Ch/Rail_Fall_Prevention_System/blob/master/wiki_image/app4.jpg)

5. [Store risk information on the Firebase server when it detects a risk](#app_api3)
6. [Send notifications to all concurrently connected clients](#app_api4)
7. App checks for push notifications and risk information (Push data such as location, date, image, etc.)

<a name="libraries"></a>
Libraries
--------------------

Use library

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

* camera.py: **Camera class** - Retrieves images from video sources.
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
(# Additionally, --width, --height can be added to specify the width and height of the image, and --do_resize can be used to resize the image or video.)

* yolo_with_plugins.py:

    **TrtYOLO class** - Create Trt YOLO object detectors with optimized YOLO models.

    **detect function** - Function for navigating objects in the picture you entered.
    * Arguments

        img: Camera captured image

        conf_th: detection threshold

    * Returns

        boxes: Coordinates of navigated objects

        scores: Inference performance of navigated objects

        classes: class of navigated objects (Name)

* visualization.py: **BBoxVisualization class** - Implement bounding boxes.
    * Arguments

        cls_dict: Dictionary to convert class ID to name

* trt_yolo.py: **load_and_detect function** - Continuously captures images from the camera and performs object detection.
    * Arguments

        cam: Camera instance (video source)
        
        trt_yolo: the TRT YOLO object detector instance

        conf_th: confidence/score threshold for object detection

        vis: for visualization

* data_upload.py

    **Upload class** - Class for posting situations on firebase cloud storage when a person inside the track is detected

    **uploadDangerData function** - Upload field photos of critical situations to storage.
    * Arguments

        img: Field photo

        filepath: Absolute path to stored directory

        filetype: Image Extension

        location: Site Location

        date: date

        state: case handling status

* networking.py: 
    **Server class** - This class is designed to notify employees directly of the situation when a person is detected inside the track.

    **sendNotification function** - The employee's app notifies the employee of the situation at risk
    * Arguments
    
        fb: firebase cloud storage instance

        img: Field image

* notification.py: 
    **first_notification function** - If people's feet touch the line of track within the platform, they will be warned with speakers
    * Arguments
  
        point: List of two-line coordinates

        cp: Detected person's foot coordinates

    * Returns
    
        noti: Warning status

    **second_notification function** - Determine if a person has fallen inside the rail

    * Arguments

        point: List of two-line coordinates
       
        cp: Detected person's foot coordinates

    * Returns: Fall staus

출처: <https://github.com/jkjung-avt/tensorrt_demos>

* Example code for running  Line detection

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

* Setting UI: **Use Tkinter module**

* Line Detection

    1. Convert images to GrayScale
    ```python
    gray = cv2.cvtColor(self.frame, cv2.COLOR_BGR2GRAY)
    ```

    2. Detect the Canny Edge
    ```python
    canny = cv2.Canny(gray, self.param_val, self.param_val * 3)
    ```

    3. Hough Transfer
    ```python
    lines = cv2.HoughLines(canny, 1, np.pi / 180, 150)
    ```

* Line Selection and Straight Detection

    1. Detect the nearest straight line from the clicked coordinates
    ```python
    for i in range(len(self.x1_points)):
        if(distance > self.dist(x, y, self.x1_points[i], self.y1_points[i], self.x2_points[i], self.y2_points[i])):
            distance = self.dist(x, y, self.x1_points[i], self.y1_points[i], self.x2_points[i], self.y2_points[i])
            index = i
    ```

    2. Check cross line
    ```python
    if self.is_cross_pt(self.now_point[0][0], self.now_point[0][1], self.now_point[1][0], self.now_point[1][1],
        self.now_point[2][0], self.now_point[2][1], self.now_point[3][0], self.now_point[3][1]
    ```
* Get new point for ROI (Case - crossed lines)

```python
def get_newpt(self):
```

* Set Margin and Get ROI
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
#### Socket(Server)
* networking.py

<a name="app_api1"></a>
Socket Server Execution Function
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
Waiting for client connections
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
Store risk information on firebase server function
```python
def uploadDangerData(self, img, filepath, filetype, location, datetime, state):
 ...
```

Add Client List Function
```python
def addClientList(client_list, client):
 ...
```

Add Client List Function End Connection Delete Client List Function 
```python
def removeClientList(client_list, client):
 ...
```

<a name="app_api4"></a>
Code to send notifications to all associated clients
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

#### Socket(Client)

Run background services in the app, wait to receive data, parse byte data received to push data such as location, date, image, etc.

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
    int bytes_read = input.read(buffer, 0, buffer.length); // Byte data received as much as buffer, data is in buffer, size return
    System.arraycopy(buffer, 0, image_data, img_offset, bytes_read);

    img_offset += bytes_read;
    //      Log.d(TAG, "img_offset ----> " + img_offset + " ");
    if (img_offset >= filesize) {
    break;
        }
    }

    // Set to bitmap imageView
    final Bitmap bm = byteToBitmap(image_data);

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
    // Create Alert
    Log.e(TAG, "알림 생성!");
    createNotification(infolist[1], infolist[2], bm, infolist[3]); // location, datetime, image name
    }
```