# OreTabPane - closeable and (optionally) draggable tabs

`OreTabPane` is based on `javax.swing.JTabbedPane` wrapped in `javax.swing.JLayer` using `OreTabPaneUI`.
As tabs, `OreTab` objects are used, which have:
* tab content - `OreTab.content` - any component;
* tab title - `OreTab.title` - also any component, the easiest way is to use `javax.swing.JLabel`;
* flag for displaying the tab close button `OreTab.closeable`.

Adding, removing, moving and selecting tabs is done using the `OreTabPane.model` model,
which implements the `OreTabModel` interface.
Default implementation of model is `DefaultOreTabModel`.

For dragging tabs, it is best to use the `OreTabTransferHandler` class,
for this you need to set the object of this class to the `OreTabPane.transferHandler` property.
It's also better to set the `OreTabPane.useTransferHandlerOnTabDragged` property to automatically start dragging.
To display an image while dragging, you can set the `OreTabPane.useDndImageRendererOnTabDragged` property to `true`,
in which case [OreDnDImageRender](OreDnDImageRender) will be used to display the image.

If you want to change how the tab behaves when the close button is clicked,
it's better to override the `OreTab.closeClicked` method.
For example, the method returns `false` (so the tab will not be removed),
then inside `java.awt.EventQueue.invokeLater` a dialog about unsaved data is displayed,
and after closing this dialog, the tab is removed (`this.pane?.model?.removeTab( this)`).

To change the display settings, it is better to use `UIManager.put` with parameters:

| Key | Description | Class of value |
| --- | --- | --- |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON_IMAGE__IDLE` | Key of default value for `OreTabPaneUI.closeButtonImageIdle` | `java.awt.Image` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON_IMAGE__HOVERED` | Key of default value for `OreTabPaneUI.closeButtonImageHovered` | `java.awt.Image` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON_IMAGE__PRESSED` | Key of default value for `OreTabPaneUI.closeButtonImagePressed` | `java.awt.Image` |
| `OreTabPaneUI.UI_KEY__DROP_LOCATION__COLOR` | Key of default value for `OreTabPaneUI.dropLocationColor` | `java.awt.Color` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__WIDTH` | Key of default value for `OreTabPaneUI.closeButtonSize.width` | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__HEIGHT` | Key of default value for `OreTabPaneUI.closeButtonSize.height` | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__PADDING_TOP` | Key for default padding of the close button from the top edge of the close button area (see description for `OreTabPaneUI.closeButtonPlaceSize`) | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__PADDING_LEFT` | Key for default padding of the close button from the left edge of the close button area (see description for `OreTabPaneUI.closeButtonPlaceSize`) | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__PADDING_BOTTOM` | Key for default padding of the close button from the bottom edge of the close button area (see description for `OreTabPaneUI.closeButtonPlaceSize`) | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__PADDING_RIGHT` | Key for default padding of the close button from the right edge of the close button area (see description for `OreTabPaneUI.closeButtonPlaceSize`) | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__TRANSLATE_X` | Key of default value for `OreTabPaneUI.closeButtonTranslate.x` | `kotlin.Int` |
| `OreTabPaneUI.UI_KEY__CLOSE_BUTTON__TRANSLATE_Y` | Key of default value for `OreTabPaneUI.closeButtonTranslate.y` | `kotlin.Int` |

An example of changing these settings:

```kotlin
javax.swing.UIManager.put(OreTabPaneUI.UI_KEY__DROP_LOCATION__COLOR, Color(255, 0, 0, 200))
javax.swing.SwingUtilities.updateComponentTreeUI(pane) // pane is OreTabPane
```

`SwingUtilities.updateComponentTreeUI` is not needed if `OreTabPane` is not created yet -
all new `OreTabPane` will use changed settings.
