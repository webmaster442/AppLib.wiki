# VirtualizingTilePanel.MakeVisible Method 
 

Forces content to scroll until the coordinate space of a <a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">Visual</a> object is visible.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Panels">Webmaster442.Applib.Panels</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public Rect MakeVisible(
	Visual visual,
	Rect rectangle
)
```


#### Parameters
&nbsp;<dl><dt>visual</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">System.Windows.Media.Visual</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">Visual</a> that becomes visible.</dd><dt>rectangle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms589713" target="_blank">System.Windows.Rect</a><br />A bounding rectangle that identifies the coordinate space to make visible.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms589713" target="_blank">Rect</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/ms589713" target="_blank">Rect</a> that is visible.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms615019" target="_blank">IScrollInfo.MakeVisible(Visual, Rect)</a><br />

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Panels_VirtualizingTilePanel">VirtualizingTilePanel Class</a><br /><a href="N_Webmaster442_Applib_Panels">Webmaster442.Applib.Panels Namespace</a><br />