# Graphics - few classes for working with graphics and images

## OreSwingSVGPathParser - parsing SVG path definition

You can take the SVG path definition (the `d` attribute of the `<path>` element) from some image,
for example, from some icon of the [Font Awesome](https://github.com/FortAwesome/Font-Awesome)
or [Material Design Icons](https://github.com/Templarian/MaterialDesign),
and call `OreSwingSVGPathParser.parse` passing this SVG path definition.

The `OreSwingSVGPathParser.parse` method will return a `Path2D.Double` object,
which can be drawn using the `Graphics2D.fill` and `Graphics2D.draw` methods:

```kotlin
val pathString: String = "M 10,30 ... z" // truncated 
        
val path: Path2D.Double = OreSwingSVGPathParser.parse(pathString)

val image = BufferedImage(24, 24, BufferedImage.TYPE_INT_ARGB)
val graphics: Graphics2D = image.createGraphics()
graphics.fill(path)
// or
graphics.draw(path)
```

## OreSwingShapeInfo - shape information :)

Suitable for storing shape information in a form similar to such an SVG images:

```xml
<svg viewBox="0 0 100 100">
    <path d="M 10,30
       A 20,20 0,0,1 50,30
       A 20,20 0,0,1 90,30
       Q 90,60 50,90
       Q 10,60 10,30 z"/>
</svg>
```

(example taken from [https://developer.mozilla.org/](https://developer.mozilla.org/ru/docs/Web/SVG/Attribute/d))

The `OreSwingShapeInfo.viewBox` property corresponds to the `viewBox` attribute of the `<svg>` element,
the `OreSwingShapeInfo.shape` property corresponds to the `<path>` element.

You can create such an object by passing it `viewBox` and `shape`:

```kotlin
val viewBox: Rectangle = Rectangle(0, 0, 100, 100)
val shape: Shape = Path2D.Double()
val info: OreSwingShapeInfo = OreSwingShapeInfo(viewBox, shape)
```

or by passing `viewBox` and SVG path definition:

```kotlin
val viewBox: Rectangle = Rectangle(0, 0, 100, 100)
val pathString: String = "M 10,30 ... z" // truncated
val info: OreSwingShapeInfo = OreSwingShapeInfo(viewBox, pathString)
```

In the last example, `pathString` will be converted to `Shape` using the `OreSwingSVGPathParser.parse` method.

You can create an image based on this object using the `OreSwingShapeInfo.toImage` method:

```kotlin
val info: OreSwingShapeInfo = OreSwingShapeInfo(viewBox, pathString)
val image: BufferedImage = info.toImage(fill = true) { graphics ->
    graphics.color = Color.RED
}
```
