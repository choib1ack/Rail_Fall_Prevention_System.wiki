# Setting and Installation

선로 추락 방지 시스템의 환경설정과 설치 방법 및 사용 라이브러리.

<h4>Contents</h4>

* [Setting](#setting)
* [Installation](#installation)
* [Libraries](#libraries)
* [API](#api)

<a name="setting"></a>
Setting
-----------------

<h4>Object Detection</h4>

* Python (version 3.6)
* CUDA (version 4.4)
* Ubuntu (or other Linux OS)
* Jetson Nano
* Webcam

<h4>APP</h4>

* Android

<a name="installation"></a>
Installation
----------------
* 학습된 YOLOv4 모델을 TensorRT엔진으로 변환
1. 학습된 YOLOv3/YOLOv4 COCO 모델을 다운로드 한 후 ONNX 모델로 변환한 뒤 TensorRT엔진으로 변환 

(YOLOv4-416을 사용한 예)

```shell
$ cd $ (HOME)/Detection/yolo
$ ./download_yolo.sh
$ python3 yolo_to_onnx.py -m yolov4-416
$ python3 onnx_to_tensorrt.py -m yolov4-416
```

2. 이미지 (dog.jpg)를 이용해 TensorRT "yolov4-416"엔진을 테스트
 ```shell
$ cd $ (HOME)/Detection
$ wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/dog.jpg -O
$ (HOME)/Pictures/dog.jpg
$ python3 trt_yolo_test.py --image $(HOME/Pictures/dog.jpg -m yolov4-416
```

<a name="libraries"></a>
Libraries
--------------------

사용 라이브러리

<h4>Contents</h4>

> Object Detection
* OpenCV (version 3.6.4)
* YOLOv4
* protobuf (version 3.8.0)
* pycuda (version 2017.1.1)
* TensorRT (version 7.1.3)
* onnx (version 1.4.1)
* Firebase

> APP 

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
3. 
> APP
