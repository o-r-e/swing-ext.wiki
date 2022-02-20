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

## OreSwingShapeTemplate - image template based on shapes

Suitable for storing shape information in a form similar to such an SVG images:

```xml
<svg viewBox="0 0 200 100" width="200" height="100">
    <path
            d="M 10,30
            A 20,20 0,0,1 50,30
            A 20,20 0,0,1 90,30
            Q 90,60 50,90
            Q 10,60 10,30 z"/>
    <path
            d="M 110,10
            L 190,90
            V 10
            H 150" />
</svg>
```

(example taken from [https://developer.mozilla.org/](https://developer.mozilla.org/ru/docs/Web/SVG/Attribute/d))

When using `OreSwingShapeTemplate`, the value of the `viewBox` attribute of the `<svg>` element
is assumed to be `0 0 <width> <height>`,
where `<width>` is the value of the `OreSwingShapeTemplate.width` property,
`<height>` is the value of the `OreSwingShapeTemplate.height` property.
The `OreSwingShapeTemplate.shapes` property matches `<path>` elements subject to the restrictions
of the `viewBox` attribute above.

The `OreSwingShapeTemplate` image template can be created in several ways, for example:

* using height, width and shapes array -
`OreSwingShapeTemplate(200, 100, shape1, shape2, ... more shapes ...)`
* using height, width and array of SVG path definitions -
`OreSwingShapeTemplate(200, 100, "M 10,30 ... 10,30 z", "M 110,10 ... H 150", ... more definitions ...)`
* using "viewBox" and shapes array -
`OreSwingShapeTemplate(Rectangle(0, 0, 200, 100), shape1, shape2, ... more shapes ...)`
* using "viewBox" and array of SVG path definitions -
`OreSwingShapeTemplate(Rectangle(0, 0, 200, 100), "M 10,30 ... 10,30 z", "M 110,10 ... H 150", ... more definitions ...)`

If SVG path definitions are used, they are converted to shapes using the `OreSwingSVGPathParser.parse` method.
When using "viewBox", the height and width of the image template become equal to `viewBox.width` and `viewBox.height`,
and the `shapes` property stores copies of the shapes passed or read from the SVG path definitions.
The coordinates of which shape copies are shifted by `viewBox.x` to the left and `viewBox.y` up.

You can create an image based on this object using the `OreSwingShapeTemplate.toImage` method:

```kotlin
val template: OreSwingShapeTemplate = OreSwingShapeTemplate(viewBox, pathString)
val image: BufferedImage = info.toImage(fill = true) { graphics ->
    graphics.color = Color.RED
}
```
