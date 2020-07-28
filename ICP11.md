# Task:
Identify an object using A Raspberry Pi (Tensor Flow & OpenCv)

# Code
from flask import Flask, request app = Flask(name) def layout(body): return f"""

<title>Raspberry Pi Image Recognizer</title> {body} """ @app.route("/") def index(): return layout("""
Select image:
""") import cv2, numpy, base64 net = cv2.dnn.readNetFromCaffe("MobileNetSSD_deploy.prototxt", "MobileNetSSD_deploy.caffemodel") CLASSES = ["background", "airplane", "bike", "bird", "boat", "bottle", "bus", "car", "cat", "chair", "cow", "table", "dog", "horse", "motorcycle", "person", "plant", "sheep", "sofa", "train", "tv"] COLORS = numpy.random.uniform(0, 255, size=(len(CLASSES), 3)) @app.route("/recognize", methods=["POST"]) def recognize(): # read input image file = numpy.asarray(bytearray(request.files["img"].read()), dtype="uint8") image = cv2.imdecode(file, cv2.IMREAD_COLOR) # recognize objects in image blob = cv2.dnn.blobFromImage(cv2.resize(image, (300, 300)), 0.007843, (300, 300), 127.5) net.setInput(blob) detections = net.forward() objects = [] # draw boxes around detected objects for i in numpy.arange(0, detections.shape[2]): confidence = detections[0, 0, i, 2] classId = int(detections[0, 0, i, 1]) if confidence >= 0.2: objects.append([CLASSES[classId], f"{confidence * 100:.3f}%"]) (height, width) = image.shape[:2] box = detections[0, 0, i, 3:7] * numpy.array([width, height] * 2) (x1, y1, x2, y2) = box.astype("int") cv2.rectangle(image, (x1, y1), (x2, y2), COLORS[classId], 1) label = f"{CLASSES[classId]}: {confidence * 100:.2f}%" textY = y1 + 16 if y1 < 32 else y1 - 16 cv2.putText(image, label, (x1 + 4, textY), cv2.FONT_HERSHEY_PLAIN, 1, COLORS[classId], 1, cv2.LINE_AA) # save image as a data URI overlay = base64.b64encode(cv2.imencode(".jpg", image)[1].tobytes()) overlay = f"data:image/jpeg;base64,{overlay.decode('ascii')}" return layout(f"""  {"".join(["".join(("", "".join((f"" for item in object)), "")) for object in objects])}
Class	Confidence
{item}
Select image:
""")
Picture of Cat
https://drive.google.com/file/d/1A6s2qyHK47U-9musl9DF4YaJW3bsiFoG/view?usp=sharing

Solution
https://drive.google.com/file/d/1A0yyPWD-Mi-Pmu9ha_2CSuVjRayg50sd/view?usp=sharing

# Lessons Learned
Learned the basics of Open CV and ML
Learned the basics of Object Identification