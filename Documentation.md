## Class name
cls_Better_Access_Barcode

## Purpose / Description
This class contains methods and properties corresponding to the class "cls_Better_Access_Barcode".

## Methods
* [ShowBarcode](#ShowBarcode)

## Properties
* [Background](#Background)
* [BarWidth](#BarWidth)
* [Control](#Control)
* [Data](#Data)
* [DisplayValue](#DisplayValue)
* [Font](#Font)
* [FontSize](#FontSize)
* [Format](#Format)
* [Height](#Height)
* [IsBold](#IsBold)
* [IsItalic](#IsItalic)
* [JsBarcodeCDN](#JsBarcodeCDN)
* [JsBarcodePathFilename](#JsBarcodePathFilename)
* [JsBarcodeSource](#JsBarcodeSource)
* [LineColor](#LineColor)
* [Margin](#Margin)
* [TextAlign](#TextAlign)
* [TextMargin](#TextMargin)
* [TextPosition](#TextPosition)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## Background

### Description:
With this property you can specify the background color of the barcode.

You can specify the background color in four ways:

- rgba-code: rgba(77,22,66,0.5)
- rgb-code: rgb(128,255,73)
- hex-code: #FF77A1
- color name: green

### Default value:
#ffffff

### Sample code:
```vba
myBarcode.Background= "#ffffff"
```

### Related to:
[LineColor](#LineColor)


## BarWidth

### Description:
With this property you can specify the width of a single bar.

### Default value:
2

### Sample code:
```vba
myBarcode.BarWidth = 2
```

### Related to:
[Height](#Height)


## Control

### Description:
This property is write only.

This property accepts an object and assigns that control to the property.

### Default value:
--

### Sample code:
```vba
Set myBarcode.Control = Me.ctlWebbrowser
```

### Related to:
--

## Data

### Description:
With this property you pass the value, which should be generated as a barcode.

### Default value:
--

### Sample code:
```vba
myBarcode.Data = "123456"
```

### Related to:
[DisplayValue](#DisplayValue)


## DisplayValue

### Description:
With this property you can specify, if the value of the barcode should be shown as text.

### Default value:
True

### Sample code:
```vba
myBarcode.DisplayValue = True
```

### Related to:
[Data](#Data), [TextAlign](#TextAlign), [TextMargin](#TextMargin), [TextPosition](#TextPosition)


## Font

### Description:
With this property you can define the font used for the text in the generated barcode.

### Default value:
Monospace

### Sample code:
```vba
myBarcode.Font = "Monospace"
```

### Related to:
[FontSize](#FontSize), [IsBold](#IsBold), [IsItalic](#IsItalic)


## FontSize

### Description:
With this property you can define the fontsize used for the text in the generated barcode.

### Default value:
12

### Sample code:
```vba
myBarcode.FontSize = 12
```

### Related to:
[Font](#Font), [IsBold](#IsBold), [IsItalic](#IsItalic)


## Format

### Description:
With this property you pass the format of the barcode to be generated.

Possible values are:

- CODE128A
- CODE128B
- CODE128C
- EAN13
- UPC
- EAN8
- EAN5
- EAN2
- CODE39
- ITF14
- MSI
- MSI10
- MSI11
- MSI1010
- MSI1110
- pharmacode
- codabar

### Default value:
CODE128

### Sample code:
```vba
myBarcode.Format= bcFormat.CODE128A
```

### Related to:
--


## Height

### Description:
With this property you can specify the height of the barcode.

### Default value:
100

### Sample code:
```vba
myBarcode.Height= 100
```

### Related to:
[BarWidth](#BarWidth)


## IsBold

### Description:
With this property you can specify, if the text in the barcode is shown bold.

### Default value:
True

### Sample code:
```vba
myBarcode.IsBold = True
```

### Related to:
[Font](#Font), [FontSize](#FontSize), [IsItalic](#IsItalic)


## IsItalic

### Description:
With this property you can specify, if the text in the barcode is shown italic.

### Default value:
True

### Sample code:
```vba
myBarcode.IsItalic = True
```

### Related to:
[Font](#Font), [FontSize](#FontSize), [IsBold](#IsBold)


## JsBarcodeCDN

### Description:
With this property you pass the url of the cdn of JsBarcode.js.

### Default value:
https://cdn.jsdelivr.net/npm/jsbarcode@3.11.0/dist/JsBarcode.all.min.js

### Sample code:
```vba
myBarcode.JsBarcodeCDN = "https://cdn.jsdelivr.net/npm/jsbarcode@3.11.0/dist/JsBarcode.all.min.js"
```
### Related to:
[JsBarcodeSource](#JsBarcodeSource), [JsBarcodePathFilename](#JsBarcodePathFilename)


## JsBarcodePathFilename

### Description:
With this property you pass the path to the JsBarcode.js file.

### Default value:
CurrentProject.Path & "\JsBarcode.all.min.js"

### Sample code:
```vba
myBarcode.JsBarcodePathFilename.PathFilename = CurrentProject.Path & "\JsBarcode.all.min.js"
```
### Related to:
[JsBarcodeSource](#JsBarcodeSource), [JsBarcodeCDN](#JsBarcodeCDN)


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

## ShowBarcode

### Description:
Calling this method creates the barcode and displays it in the webbrowser control.

### Sample code:
```vba
myBarcode.CreateChart
```

### Related to:
-- 

## LineColor

### Description:
With this property you can specify the line color of the barcode.

You can specify the line color in four ways:

- rgba-code: rgba(77,22,66,0.5)
- rgb-code: rgb(128,255,73)
- hex-code: #FF77A1
- color name: green

### Default value:
#000000

### Sample code:
```vba
myBarcode.LineColor= "#000000"
```

### Related to:
[Background](#Background)

## Margin

### Description:
With this property you can set the space margin around the barcode.

### Default value:
10

### Sample code:
```vba
myBarcode.Margin = 10
```

### Related to:
--

## TextAlign

### Description:
With this property you can set the horizontal alignment of the text.

Posible values are:
- taLeft
- taCenter
- taRight

### Default value:
bcTextAlign.taCenter

### Sample code:
```vba
myBarcode.TextAlign = bcTextAlign.taCenter
```

### Related to:
[DisplayValue](#DisplayValue), [TextMargin](#TextMargin), [TextPosition](#TextPosition)


## TextMargin

### Description:
With this property you can set the space between the barcode and the text.

### Default value:
10

### Sample code:
```vba
myBarcode.TextMargin = 10
```

### Related to:
[DisplayValue](#DisplayValue), [TextAlign](#TextAlign), [TextPosition](#TextPosition)


## TextPosition

### Description:
With this property you can set the vertical position of the text.

Posible values are:
- tpBottom
- tpTop

### Default value:
bcTextPosition.tpBottom

### Sample code:
```vba
myBarcode.TextPosition = bcTextPosition.tpBottom
```

### Related to:
[DisplayValue](#DisplayValue), [TextAlign](#TextAlign), [TextMargin](#TextMargin)