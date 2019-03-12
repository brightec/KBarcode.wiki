# Under the Hood

If you wish to understand what this library is actually doing, reference this section where we dive into the details.

## Camera Source

[Camera2Source.kt](https://github.com/brightec/KBarcode/blob/master/kbarcode/src/main/java/uk/co/brightec/kbarcode/camera/Camera2Source.kt)

We are using the [Camera2 API's](https://developer.android.com/reference/android/hardware/camera2/package-summary). These are the new(ish) API's which replace the now deprecated Camera1 API's.

### Opening

The first step to using the camera to capture images (frames) is to open a camera.

First you need a `CameraManager` which can be retrieved from a `Context` by:
```
context.getSystemService(CAMERA_SERVICE) as CameraManager
```

Next you need the id of the camera you wish to open. See `fun selectCamera(): String` for our implementation, but you could use a specific characteristic about a camera to help you choose, or simply take the first one.

Now ask the `CameraManager` to open the camera, passing an id and a callback so you know when the camera is opened (and can handle any errors):

```
cameraManager.openCamera(cameraId, callback, handler)
```

Within the callback you will be given a `CameraDevice`, which you can think of as your camera.

### Creating a Session

To actually receive any frames from the camera you create a session and set a request. Think of a session as your photo shoot, and you requesting poses from your model.

To start a session call `cameraDevice.createCaptureSession(surfaces, callback, handler)`, passing your surfaces and a callback so you know when your session is configured.

The surfaces you pass in, are where you want your frames to get sent to. For example a `SurfaceView` to show a preview, or an `ImageReader` to process a frame yourself.

Within `fun onConfigured(session: CameraCaptureSession)` of your callback, you will then need to make your requests. You do this using a `CaptureRequest.Builder` and then calling a request method on your `CameraCaptureSession`. Which method you call depends on your situation, but for a preview to display to the user, you can use `session.setRepeatingRequest(request, listener, handler)`.

## Recognising a Barcode

We use Firebase MLKit to do barcode detection. See [Firebase docs](https://firebase.google.com/docs/ml-kit/read-barcodes) for more information on this.

In order to make the code more understandable (and separate concerns), we have mimicked the structure of the [Firebase sample](https://github.com/firebase/quickstart-android/tree/master/mlkit) by providing an interface (`VisionImageProcessorSingle`), base (`VisionImageProcessorSingleBase`) and barcode implementation (`BarcodeProcessorSingle`). The combination of these keep track of whats currently being processed, call into firebase to process the frame and report back the results in an abstracted manner.

We call into these classes from the `Camera2Source` by adding an `ImageReader` surface to the session request. Then using an `OnImageAvailableListener`, we check if a frame is still currently being processed. If it is we just drop the frame (knowing another will be along in a minute anyway) or request that that frame be processed. Using two callbacks, `onBarcodeListener` and `onImageProcessed` we pass the results back and ensure that any frame get closed, ensuring we don't leak any resources.

### Output Size

When creating our `ImageReader` surface we need decide the size we would like output. In order to what know sizes the camera can output we query the characteristics:
```
val characteristics = cameraManager.getCameraCharacteristics(cameraId)
val configs = characteristics.get(CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP)
    ?: throw IllegalStateException()
val sizes = configs.getOutputSizes(IMAGE_FORMAT)
```

For the `IMAGE_FORMAT` we use `ImageFormat.YUV_420_888`, which Firebase recommend.

To choose a size requires two considerations:

-   The smaller the size the quicker it is processed
-   The larger the size the better quality the results will be

If you break down what a barcode is, it can give an indication of what sort of size you would require to get good results.

For example, EAN-13 barcodes are made up of bars and spaces that are 1, 2, 3, or 4 units wide. Therefore an EAN-13 barcode image ideally has bars and spaces that are at least 2, 4, 6, and 8 pixels wide respectively. 2 pixels for each unit providing sufficient width for recognition. Since an EAN-13 barcode is 95 units wide in total, the barcode should be at least 190 pixels (95 units \* 2 pixels) wide.

Therefore depending on the barcode formats we support we can deduce a minimum width we would like our barcode image to be.

We also need to consider how far away the user holds the camera from the barcode. For example on a Google Pixel, holding an EAN-13 barcode (2.5cm in width) 5cm away from the camera lens means the barcode occupies roughly 50% of resulting image.

Combining these together results in:
```
val maxSizedFormat = barcodeFormats.maxBy { it.getMinWidth() ?: 0 }
val minWidth = maxSizedFormat?.getMinWidth() ?: BARCODE_FORMAT_ALL_MIN_WIDTH
val minWidthProportioned = minWidth / BARCODE_SCREEN_PROPORTION
val largeEnoughSizes = sizes.filter { it.width > minWidthProportioned }
return if (largeEnoughSizes.isNotEmpty()) {
    largeEnoughSizes.minBy { it.width }
} else {
    sizes.maxBy { it.width }
} ?: sizes[0]
```

See `_Int.getMinWidth()` for the minimum widths for specific barcode formats.

### Rotation

To help Firebase process the frame they require a rotation to passed into `FirebaseVisionImage.fromMediaImage(image, rotation)`. To calculate this rotation we have to use two pieces of information:

-   The devices orientation, which way up the user is holding the phone.
-   The camera sensor orientation

When device manufacturers build their phones they sometimes mount the camera sensors in different orientations (typically at 90 or 270 degrees) to help them manage the minimal space available inside the phone.

See `Camera2Source.getRotationCompensation()` and [Firebase Docs](https://firebase.google.com/docs/ml-kit/android/read-barcodes#2-run-the-barcode-detector) for the code and more information.

### Differences with Firebase Sample

#### VisionImageProcessorSingleBase vs VisionProcessorBase

Although we have mimicked the structure of the [Firebase sample](https://github.com/firebase/quickstart-android/tree/master/mlkit), there are some notable differences in our implementations.

You can think of their [VisionProcessorBase](https://github.com/firebase/quickstart-android/blob/master/mlkit/app/src/main/java/com/google/firebase/samples/apps/mlkit/kotlin/VisionProcessorBase.kt) as our VisionImageProcessorContinuousBase. They continuously process frames (whether they have changed or not) and ultimately result in a graphical overlay on the screen.

In our VisionImageProcessorSingleBase we only process the frames we are given, and wont process the same frame again. The reason we have gone for this approach is that we didn't want our library to assume you want a graphical overlay. In fact for our original use case we didn't. So we refactored the Firebase example approach to better suit our needs, whilst hopefully not limiting that use case.

#### process(Image, FrameMetadata)

We added a method to the interface `VisionImageProcessorSingle` (`VisionImageProcessor` in the Firebase sample):
```
fun process(image: Image, frameMetadata: FrameMetadata)
```
This method is almost identical to the existing `process` methods, just instead of a `Bitmap` or `ByteBuffer` we use an `android.media.Image` to to create a `FirebaseVisionImage`.

## Camera Configuration

With Camera2 API's comes many options you can apply to your camera requests, from color correction to lens aperture.

### Feature Availability

The wide array of devices and manufacturers available means that there are many different features available for different devices. Not all devices have all the features. Therefore when adding options to your requests you should query the characteristics of the camera and select the appropriate setting.

To request the use of feature, add it to your request via the set method on `CaptureRequest.Builder`:
```
builder.set(CaptureRequest.FEATURE_CONST, value)
```

### Auto Focus

`CaptureRequest.CONTROL_AF_MODE`

For a barcode scanner, we want the camera to continually seek the correct focus, therefore using `CONTROL_AF_MODE_CONTINUOUS_PICTURE` is a good option, if it's available.

## Architecture

<div align="center">
  <img height="500" src="https://github.com/brightec/KBarcode/blob/master/DiagramArchitecture.png">
</div>

We have tried, wherever possible, to separate concerns. This has resulted in 4 main classes.

### BarcodeView

For the majority of users, this is view you will incorporate into your apps. It is the main touch point with the library.

It has responsibility for managing the `SurfaceView` which renders the preview, and coordinating with the BarcodeScanner.

### BarcodeScanner

This class manages the connection between the `CameraSource` and `BarcodeProcessorSingle`. It also manages the connection with any additional surfaces passed in, for example the `SurfaceView` that the `BarcodeView` passes in.

Some users may wish to interact directly with this class, if they have a special use case.

### CameraSource

This class is responsible for managing the camera. For more information on the camera implementation see above.

### BarcodeProcessorSingle

This class is responsible for managing the processing of barcodes. For more information on the this see above.
