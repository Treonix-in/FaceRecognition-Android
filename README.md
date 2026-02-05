

# FaceRecognition-Android
<p align="left">Real-time face recognition with 99.9% accuracy | Face liveness detection | Android-optimized</p>

## ✨ Key Features  
- `Real-time processing` under 200ms latency

- `Liveness detection` prevents photo/video spoofing

- `Lightweight` APK under 35MB  

- Compliant with ISO/IEC 30107-1 biometric standards  

- All data processed locally (no cloud transmission)





## Screenshots
<p float="left">
  <img src="https://github.com/kby-ai/FaceRecognition-Android/assets/125717930/d896a060-0605-48ff-a774-4d767aac1d3c" width=200/>
  <img src="https://github.com/kby-ai/FaceRecognition-Android/assets/125717930/3dba3854-aad1-4b18-b146-7bbdd02241f2" width=200/>
  <img src="https://github.com/kby-ai/FaceRecognition-Android/assets/125717930/84a06eb8-4892-4c09-a6e0-1a4fb364293b" width=200/>
</p>

<p float="left">
  <img src="https://github.com/kby-ai/FaceRecognition-Android/assets/125717930/c0b6ae43-6995-4b6f-b14f-cd0bfec4adc7" width=200/>
  <img src="https://github.com/kby-ai/FaceRecognition-Android/assets/125717930/14a3da8e-743c-48b9-853b-9f3ab7abcf29" width=200/>
  <img src="https://github.com/kby-ai/FaceRecognition-Android/assets/125717930/acbc36b8-dc05-4602-970a-b195f2f4b58c" width=200/>
</p>


## About SDK

### 1. Set up
1. Copy the SDK (`libfacesdk` folder) to the `root` folder in your project.

2. Add SDK to the project in `settings.gradle`.
```bash
include ':libfacesdk'
```

3. Add dependency to your `build.gradle`.
```bash
implementation project(path: ':libfacesdk')
```

### 2. Initializing an SDK

- Step One

To begin, you need to activate the SDK using the license that you have received.
```kotlin
FaceSDK.setActivation("...")
```

If activation is successful, the return value will be `SDK_SUCCESS`. Otherwise, an error value will be returned.

- Step Two

After activation, call the `SDK`'s initialization function.
```kotlin
FaceSDK.init(getAssets());
```
If initialization is successful, the return value will be `SDK_SUCCESS`. Otherwise, an error value will be returned.

### 3. SDK Classes
  - FaceDetectionParam
  
    This class serves as the input parameter for face detection, allowing the inclusion of face liveness detection and specifying the desired liveness detection level.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Check liveness        | boolean    | check_liveness |
    | Check liveness level        | int    | check_liveness_level |

    When check_liveness_level is set to `0`, the liveness detection achieves high accuracy.
    When check_liveness_level is set to `1`, the liveness detection operates with light weight.

### 4. APIs
#### - Face Detection and Liveness Detection

The `FaceSDK` offers a single function for detecting faces, allowing the inclusion of face liveness detection and specifying the desired liveness detection level.
```kotlin
FaceSDK.faceDetection(bitmap, param)
```

This function requires two parameters: a `Bitmap` object and a `FaceDetectionParam` object that enables various processing functionalities.

The return value of the function is a list of `FaceBox` objects. Each `FaceBox` object contains the detected face rectangle, liveness score, and facial angles such as `yaw`, `roll`, and `pitch`.


#### - Create Templates

The `FaceSDK` provides a function that can generate a `template` from a `Bitmap` image. This `template` can then be used to verify the identity of the individual image captured.

```kotlin
byte[] templates = FaceSDK.templateExtraction(bitmap, faceBox);
```

The `SDK`'s `template` extraction function takes two parameters: a `Bitmap` object and an object of `FaceBox`. 

The function returns a byte array, which contains the `template` that can be used for person verification.

#### - Calculation similarity

The `similarityCalculation` function takes a byte array of two `template`s as a parameter. 

```kotlin
float similarity = FaceSDK.similarityCalculation(templates1, templates1);
```

It returns the similarity value between the two `template`s, which can be used to determine the level of likeness between the two individuals.

#### - Yuv to Bitmap
The `SDK` provides a function called `yuv2Bitmap`, which converts a `yuv` frame to a `Bitmap`. Since camera frames are typically in `yuv` format, this function is necessary to convert them to `Bitmap`. The usage of this function is as follows:
```kotlin
Bitmap bitmap = FaceSDK.yuv2Bitmap(nv21, image.getWidth(), image.getHeight(), 7);
```
The first parameter is an `nv21` byte array containing the `yuv` data. 

The second parameter is the width of the `yuv` frame, and the third parameter is its height. 

The fourth parameter is the `conversion mode`, which is determined by the camera orientation.

To determine the appropriate `conversion mode`, the following method can be used:
```kotlin
 1        2       3      4         5            6           7          8

 888888  888888      88  88      8888888888  88                  88  8888888888
 88          88      88  88      88  88      88  88          88  88      88  88
 8888      8888    8888  8888    88          8888888888  8888888888          88
 88          88      88  88
 88          88  888888  888888
```

