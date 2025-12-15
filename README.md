# 🏓 Padel Player Keypoints Detection (YOLOv8 Pose)

## Project Description
This project applies **YOLOv8 Pose** to detect padel players and estimate their body keypoints. The model identifies player posture, movement, and joint positions, enabling applications such as technique analysis, coaching assistance, real-time sports analytics, and automated video breakdown.

---

## Dataset Description
The dataset is hosted on **Roboflow** and downloaded automatically inside the notebook:

```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("plaimaker").project("padel-mhxdf")
version = project.version(4)
dataset = version.download("yolov8")
