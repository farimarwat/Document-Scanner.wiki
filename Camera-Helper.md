CameraHelper by **Document Scanner** provides functionality of taking pictures either full or any card size. It shows a rectangle on  previewview in case of ID Card capture. Below are the full documentation of CameraHelper by Document Scanner.

<a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/camerahelper/camerahelper.png"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/camerahelper/camerahelper.png" width="30%" height="30%" /></a>

## Implementation
```
implementation 'io.github.farimarwat.camerahelper:1.0'
```
## Usage:
```
 val intent = Intent(mContext,CameraActivity::class.java)
 startActivity(intent)
```

## Getting Result:
Set a Camera listener and get resulted bitmaps
```
CameraActivity.setCameraListener(object :CameraListener{
    override fun onCaptured(image: Bitmap?) {
		//This method is called on each capture.
		//Any one can also play a sound e.g. camera sound here
    }

    override fun onCaptureCompleted(list: List<Bitmap>) {
        // This method is called after successfully capture completed.
		//For example, it is called after taking both sides of ID Card, 
		//in case of taking both sides (front, back)
    }

    override fun onError(error: String) {
        Timber.e("Error: ${error}")
    } })
```
## Setting Properties:

1. This method is used to set Card size. There are three different sizes already available but any one can pass a custom size e.g., ("1:1")
Default Sizes:
```
CameraActivity.ID_CARD_SQUARE
CameraActivity.ID_CARD_DEFAULT
CameraActivity.ID_CARD_LARGE`
```
**Example:**
```
CameraActivity.setCardSize(CameraActivity.ID_CARD_DEFAULT)
```
**Custom Example:**
```
CameraActivity.setCardSize("9:16")
```
2. This method is used to determine if task is to take front and backside or single side.
```
CameraActivity.setIsDoubleSide(true) //Default is  true
```
3. To determine if task is to take cropped picture and show frame or not.
```
CameraActivity.setIsCropped(false) // Default is true
```
4. To set Frame borders.
```
CameraActivity.setRectBorder(drawable)
```
5. To change camera capture icon.
```
CameraActivity.setCaptureIcon(drawable)
```
6. To set camera switch icon.
```
CameraActivity.setSwitchIcon(drawable)
```