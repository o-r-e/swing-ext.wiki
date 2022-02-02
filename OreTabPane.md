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

Some options for displaying tab close buttons are in `OreTabPaneUI`:

* `OreTabPaneUI.closeButtonDefaultColorIdle`, `OreTabPaneUI.closeButtonDefaultColorHovered`,
`OreTabPaneUI.closeButtonDefaultColorPressed` - close button colors for various states;
* `OreTabPaneUI.closeButtonWidth`, `OreTabPaneUI.closeButtonHeight` - default close button width and height, in pixels;
* `OreTabPaneUI.closeButtonPaddingTop`, `OreTabPaneUI.closeButtonPaddingLeft`, `OreTabPaneUI.closeButtonPaddingBottom`,
`OreTabPaneUI.closeButtonPaddingRight` -
the default padding of the close button from the edges of the close button area, in pixels;
* `OreTabPaneUI.closeButtonTranslateX`, `OreTabPaneUI.closeButtonTranslateY` -
The default offset of the close button relative to the close button's area, in pixels;

You can also change the color used to draw the drop location when dragging tabs -
this is the `OreTabPaneUI.dropLocationDefaultColor` property.

If you want to change how the tab behaves when the close button is clicked,
it's better to override the `OreTab.closeClicked` method.
For example, the method returns `false` (so the tab will not be removed),
then inside `java.awt.EventQueue.invokeLater` a dialog about unsaved data is displayed,
and after closing this dialog, the tab is removed (`this.pane?.model?.removeTab( this)`). 
