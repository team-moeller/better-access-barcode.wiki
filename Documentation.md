## Class name
cls_Better_Access_Barcode

## Purpose / Description
This class contains methods and properties corresponding to the class "cls_Better_Access_Barcode".

## Methods
* [ShowBarcode](#ShowBarcode)

## Properties
* [JsBarcodeSource](#JsBarcodeSource)
* [JsBarcodeCDN](#JsBarcodeCDN)
* [JsBarcodePathFilename](JsBarcodePathFilename)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## JsBarcodeSource

### Description:
With this property you can specify where the JsBarcode.js file is located.

Possible values are:

- CDN
- LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

### Default value:
CDN

### Sample code:
```vba
myBarcode.JsBarcodeSource = bcScriptSource.CDN
```
### Related to:
[JsBarcodeSource](#JsBarcodeSource), [JsBarcodeCDN](#JsBarcodeCDN)

