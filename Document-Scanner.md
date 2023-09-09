# True Scanner / Document Scanner
Document Scanner is a core component of the SDK and is super easy to implement.  Any junior level android developer can implement and make a professional app using True Scanner SDK in just a single day.
This Document Scanner SDK is highly customizable and has high quality results. It is completely free to use it in your commercial projects but with limited services.

## Implementation
```
implementation 'io.github.farimarwat:documentscanner:1.0'
```

## Usage
First get instance of the Document Scanner. It has builder pattern to get the object. Setting key field is optional. The key is only for pro users.
**Note: You can initialize the instance using coroutine.**
```
private var mDocumentScanner: DocumentScanner = DocumentScanner.Builder(mContext)
	// .setKey("your-license-key-goes-here-")
   	 .build()
```

## Methods
### Method 1: 
``
scanDocument(bitmap:Bitmap, mode:Int, blackpoints:Int, whitepoints:Int, ksize:Int)
``
### Example:
```
val bitmap = mDocumentScanner.scanDocument(
            bitmap, DocumentScanner.MODE_BOOK
     )
```
### Details:

This method takes five arguments. First is required and all others are optional.

**A.** One is the target bitmap.

**B.** Second is mode. There are three available modes for this method. 
1. **DocumentScanner.MODE_BOOK** (To scan and clean images of books, notes, transcripts etc.)
2. **DocumentScanner.MODE_DOCUMENT** (To scan colored documents e.g., cards, certificates)
3. **DocumentScanner.MODE_BLACKANDWHITE** (To get black and white copy).


**C.** Black points to select by algorithm (0,255). 66 is default.

**D.** White points to select by algorithm (0,255). 160 is default.

**E.** KSize is kernal size to select the region by algorithm. 51 is default.

**Note: You can change and adjust all the arguments to get optimal result.**

### Sample Book Mode:
|  Original | Scanned  |
| ------------ | ------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/book_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/book_original.jpeg" width="50%" height="50%" /></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/book_scanned.png"> <img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/book_scanned.png" width="50%" height="50%" /> </a> |

### Sample Document Mode:
|  Original | Scanned  |
| ------------ | ------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/document_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/document_original.jpeg" width="50%" height="50%" /></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/document_scanned.png"> <img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/document_scanned.png" width="50%" height="50%" /> </a> |
### Sample Black & White Mode:
|  Original | Scanned  |
| ------------ | ------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/bnw_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/bnw_original.jpeg" width="50%" height="50%" /></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/bnw_scanned.png"> <img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/bnw_scanned.png" width="50%" height="50%" /> </a> |

### Method 2:
``
enhanceText(bitmap:Bitmap)
### Example:
```
val bitmap = mDocumentScanner.enhanceText(bitmap)
```
### Details:
This method is used to remove background designs from a document and give result in simple gray format.

### Sample:
|  Original |Scanned   |
| ------------ | ------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/enhance_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/enhance_original.jpeg" width="50%" height="50%"/></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/enhance_scanned.png"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/enhance_scanned.png" width="50%" height="50%"/></a>  |


### Method 3:
``
beautify(bitmap: Bitmap)
``

### Example:
```
val bitmap =mDocumentScanner.beautify(bitmap)
```
### Details:
This method increase color intensity of any page or document either colored or black N white.

**Note: Beautify can be applied after method 1 to get a professional quality.**

### Sample:
|  Original |Beautify   |
| ------------ | ------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/document_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/document_original.jpeg" width="50%" height="50%"/></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/beautify.png"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/beautify.png" width="50%" height="50%"/></a>  |


### Method 4:
``
deShadow(bitmap: Bitmap)
``
### Example:
```
val bitmap =mDocumentScanner.deShadow(bitmap)
```
### Details:
This method is used to remove shadow from any document or page that can not be removed by method 1 (in all three modes). Deshedow removes all kind of gray or black shadow from either colored documents or black N white and gives high and professional quality.

**Note: DeShadow method uses a complex algorithm and is expensive in context of time. It takes more time than other methods. So it is recommended to downsize image before scanning.**

### Sample:
|  Original |Deshadow   | Beautify after Deshadow|
| ------------ | ------------ |------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/deshadow_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/deshadow_original.jpeg" width="50%" height="50%"/></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/deshadow.png"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/deshadow.png" width="50%" height="50%"/></a>  |<a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/deshadowPlusbeautify.png"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/deshadowPlusbeautify.png" width="50%" height="50%"/></a>|


### Method 5:
``
image_resize(bitmap: Bitmap,percentage:Float)
``
### Example:
```
val bitmap = mDocumentScanner.image_resize(bitmap ,0.5f)
```
### Details:
This method takse two arguments one is the target image and second is percentage (0.1 to 1). For example if you want to downsize any image upto half of its width and height then 0.5 is considered. This is a native method (written in c++). Ratio is maintained during resize.

### Method 6:
``
resize(imaged: Bitmap, maxWidth: Int, maxHeight: Int)
``
### Example:
```
val bitmap = DocumentScanner.resize(image,100,100)
```
### Details:
This is yet another static method to resize any image providing its width and height. This will maintain its ratio as well.

### Method 7:
``
rotate(image:Bitmap,degree:Float)
``
### Example:
```
val bitmap = DocumentScanner.rotate(image,90f)
```
### Details:
This is a static method to rotate giving any degree.



### Method 8:
``
deblurText(bitmap:Bitmap, a:Int, b:Int)
``
### Example:
```
val bitmap = mDocumentScanner.deblurText(bitmap,a,b)
```
### Details:
This method takes 3 arguments.
1. Target bitmap
2. a is used to controle white points in image. Range is (0-255)
3. b is used to controle black points in image. Range is(0-255)

Note: Use sliders to test a and b in one shot. Example:
```
binding.slidera.addOnChangeListener(Slider.OnChangeListener { _, value, fromUser ->
            a = value.toInt()
            mDocumentScanner.deblurText(bitmap,a,b)
        })
```
### Sample:
|  Original |DeBlured   |
| ------------ | ------------ |
|  <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/blur_original.jpeg"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/blur_original.jpeg" width="50%" height="50%"/></a> | <a href="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/blur_scanned.png"><img src="https://github.com/farimarwat/Document-Scanner/blob/main/images/scandocument/blur_scanned.png" width="50%" height="50%"/></a>  |

