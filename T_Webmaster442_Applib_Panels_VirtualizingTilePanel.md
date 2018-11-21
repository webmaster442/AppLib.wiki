# VirtualizingTilePanel Class
 

A Virtualizing Tile Panel implementation


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms615925" target="_blank">System.Windows.Threading.DispatcherObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">System.Windows.Media.Visual</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms590078" target="_blank">System.Windows.UIElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms602714" target="_blank">System.Windows.FrameworkElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms611631" target="_blank">System.Windows.Controls.Panel</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms617896" target="_blank">System.Windows.Controls.VirtualizingPanel</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Panels.VirtualizingTilePanel<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Panels">Webmaster442.Applib.Panels</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class VirtualizingTilePanel : VirtualizingPanel, 
	IScrollInfo
```

The VirtualizingTilePanel type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel__ctor">VirtualizingTilePanel</a></td><td>
Creates a new instance of VirtualizingTilePanel</td></tr></table>&nbsp;
<a href="#virtualizingtilepanel-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_CanHorizontallyScroll">CanHorizontallyScroll</a></td><td>
Gets or sets a value that indicates whether scrolling on the horizontal axis is possible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_CanVerticallyScroll">CanVerticallyScroll</a></td><td>
Gets or sets a value that indicates whether scrolling on the vertical axis is possible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_ChildSize">ChildSize</a></td><td>
Accessor for the child size dependency property</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_ExtentHeight">ExtentHeight</a></td><td>
Gets the vertical size of the extent.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_ExtentWidth">ExtentWidth</a></td><td>
Gets the horizontal size of the extent.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_HorizontalOffset">HorizontalOffset</a></td><td>
Gets the horizontal offset of the scrolled content.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_ScrollOwner">ScrollOwner</a></td><td>
Gets or sets a <a href="http://msdn2.microsoft.com/en-us/library/ms612678" target="_blank">ScrollViewer</a> element that controls scrolling behavior.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_VerticalOffset">VerticalOffset</a></td><td>
Gets the vertical offset of the scrolled content.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_ViewportHeight">ViewportHeight</a></td><td>
Gets the vertical size of the viewport for this content.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Panels_VirtualizingTilePanel_ViewportWidth">ViewportWidth</a></td><td>
Gets the horizontal size of the viewport for this content.</td></tr></table>&nbsp;
<a href="#virtualizingtilepanel-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_ArrangeOverride">ArrangeOverride</a></td><td>
Arrange the children
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms598098" target="_blank">FrameworkElement.ArrangeOverride(Size)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_LineDown">LineDown</a></td><td>
Scrolls down within content by one logical unit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_LineLeft">LineLeft</a></td><td>
Scrolls left within content by one logical unit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_LineRight">LineRight</a></td><td>
Scrolls right within content by one logical unit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_LineUp">LineUp</a></td><td>
Scrolls up within content by one logical unit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_MakeVisible">MakeVisible</a></td><td>
Forces content to scroll until the coordinate space of a <a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">Visual</a> object is visible.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_MeasureOverride">MeasureOverride</a></td><td>
Measure the children
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms598227" target="_blank">FrameworkElement.MeasureOverride(Size)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_MouseWheelDown">MouseWheelDown</a></td><td>
Scrolls down within content after a user clicks the wheel button on a mouse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_MouseWheelLeft">MouseWheelLeft</a></td><td>
Scrolls left within content after a user clicks the wheel button on a mouse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_MouseWheelRight">MouseWheelRight</a></td><td>
Scrolls right within content after a user clicks the wheel button on a mouse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_MouseWheelUp">MouseWheelUp</a></td><td>
Scrolls up within content after a user clicks the wheel button on a mouse.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_OnItemsChanged">OnItemsChanged</a></td><td>
When items are removed, remove the corresponding UI if necessary
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms590059" target="_blank">VirtualizingPanel.OnItemsChanged(Object, ItemsChangedEventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_PageDown">PageDown</a></td><td>
Scrolls down within content by one page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_PageLeft">PageLeft</a></td><td>
Scrolls left within content by one page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_PageRight">PageRight</a></td><td>
Scrolls right within content by one page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_PageUp">PageUp</a></td><td>
Scrolls up within content by one page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_SetHorizontalOffset">SetHorizontalOffset</a></td><td>
Sets the amount of horizontal offset.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Panels_VirtualizingTilePanel_SetVerticalOffset">SetVerticalOffset</a></td><td>
Sets the amount of vertical offset.</td></tr></table>&nbsp;
<a href="#virtualizingtilepanel-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Panels_VirtualizingTilePanel_ChildSizeProperty">ChildSizeProperty</a></td><td>
Dependency property for Child Size</td></tr></table>&nbsp;
<a href="#virtualizingtilepanel-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_DependencyObjectExtensions_FindChild__1">FindChild(T)()</a></td><td>Overloaded.  
Finds the nearest child of the specified type, or null if one wasn't found.
 (Defined by <a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_DependencyObjectExtensions_FindChild__1_1">FindChild(T)(String)</a></td><td>Overloaded.  
Find a Child of a specified type in a container
 (Defined by <a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_DependencyObjectExtensions_FindChildren__1">FindChildren(T)</a></td><td>
Finds all children of a specified type in a container
 (Defined by <a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_DependencyObjectExtensions_GetChildObjects">GetChildObjects</a></td><td>
Get all children objects of a container
 (Defined by <a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_DependencyObjectExtensions_IsDesignMode">IsDesignMode</a></td><td>
Returns true, if the current dependency object is loaded in a designer
 (Defined by <a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_DependencyObjectExtensions_UpdateAllBindings">UpdateAllBindings</a></td><td>
Updates all bindings of a dependency object
 (Defined by <a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr></table>&nbsp;
<a href="#virtualizingtilepanel-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Panels">Webmaster442.Applib.Panels Namespace</a><br />