## Original algorithm

- Image Blur
- Detect object which color is orange (HSV (0, 150, 150) ~ (25, 255, 255))
- Find maximum of contour object.

## Updated algorithm

- Image Blur
- Detect object which color is orange (HSV (0, 150, 150) ~ (25, 255, 255))
- Reverse Sort contour area size of objects.
- Get each detected objects center positions and radius.
- If object radius min 7 and max 60, the object position y >= half of screen then that is ball.


## Result

![Ball with giant block close capture](https://lh6.googleusercontent.com/NCIFia7oFiNY4radKkT0SIvm4C4JBNER1Y0iFukjLe8qqH1Qybs3hpcdmFWI4Q5MtpVId6vi-cOYGf4=w2878-h1462)

![Ball with giant block far capture](https://lh6.googleusercontent.com/7qKq1Wceque6C5Y9JX7g9qpCf2ykXcxuXtot_y7Ff3Tog9XaNOffBrLSnnkHIkVnojMSYX0Yx3CqniA=w2878-h1462)

## In Android

![Detect ball from android](https://lh4.googleusercontent.com/OUoy1swuduG4cbjBaPEkXOkhh3mz_kp6AKSGhBPNNPdyV7LNMWbdN6Cz6SSnKeNt6EiaDJPhtfIPC0U=w2876-h1462)
- The red line is half of screen height which is detect ball cutline.

## Logs

```
06-06 20:52:09.643 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 221.5 447.0)
06-06 20:52:09.893 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 208.0 432.0)
06-06 20:52:09.938 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 221.5 464.0)
06-06 20:52:09.998 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 225.5 444.0)
06-06 20:52:10.078 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 227.5 444.028564453125)
06-06 20:52:10.168 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 280.5 464.0)
06-06 20:52:10.213 14363-14363/com.futsal.manager D/FutsalManager: [OpenCVModuleProcesser] {DetectCircleFromFrameImage} (Ball Position: 288.5 450.0)
```