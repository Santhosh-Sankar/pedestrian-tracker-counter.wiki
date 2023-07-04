# Pedestrian Detection, Tracking and Counting using Yolov3 and DeepSORT (Simple Online and Realtime Tracking with a Deep Association Metric) 

The primary purpose of this project is to track and count pedestrians using Yolov3 and DeepSORT and compare the difference in performance with Faster RCNN which was used as object detector by the authors. As the authors weren't clear on which dataset they trained their Faster RCNN model, the Inception v2 trained on COCO dataset was used for performance comparison.   

## Detailed Results

The following table provides the detailed tracking performance results of DeepSORT tracker with Yolov3 and Inceptionv2 (FrRCNN) as object detectors against CLEAR-MOT and HOTA metrics.


| Metric         | Yolov3 & DeepSORT | Faster RCNN & DeepSORT |
| :-----------:  | :---------------: | :--------------------: |
| **HOTA**       | 33.226            | 31.911                 |
| **MOTA**       | 33.476            | 27.716                 |
| **MOTP**       | 75.065            | 72.055                 |
| **MT**         | 75                | 76                     |
| **ML**         | 210               | 236                    |
| **FP**         | 7225              | 9560                   |
| **FN**         | 65585             | 69658                  |
| **Rcll**       | 40.597            | 36.908                 |
| **Prcn**       | 86.118            | 80.977                 |
| **AssA**       | 36.797            | 39.415                 |
| **DetA**       | 30.459            | 26.702                 |
| **AssRe**      | 41.491            | 44.383                 |
| **AssPr**      | 68.809            | 69.633                 |
| **DetRe**      | 32.602            | 28.963                 |
| **DetPr**      | 69.159            | 63.562                 |
| **LocA**       | 78.031            | 75.971                 |
| **ID Sw.**     | 637               | 589                    |
| **Frag**       | 1506              | 1431                   | 

### Plots

#### 1. Yolov3 and DeepSORT
<p align='center'>
    <img src="https://github.com/Santhosh-Sankar/pedestrian-detection-tracking-counting/blob/main/results/yolov3.png" alt="animation" width="600"/>
</p>

#### 2. Faster RCNN (Inceptionv2) and DeepSORT
<p align='center'>
    <img src="https://github.com/Santhosh-Sankar/pedestrian-detection-tracking-counting/blob/main/results/frcnn.png" alt="animation" width="600"/>
</p>
