# EditableSlider Class
 

EditableSlider


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms615925" target="_blank">System.Windows.Threading.DispatcherObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">System.Windows.Media.Visual</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms590078" target="_blank">System.Windows.UIElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms602714" target="_blank">System.Windows.FrameworkElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms609826" target="_blank">System.Windows.Controls.Control</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms609797" target="_blank">System.Windows.Controls.ContentControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms617852" target="_blank">System.Windows.Controls.UserControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Controls.EditableSlider<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Controls">Webmaster442.Applib.Controls</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class EditableSlider : UserControl, 
	IComponentConnector
```

The EditableSlider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Controls_EditableSlider__ctor">EditableSlider</a></td><td>
Creates a new instance of EditableSlider</td></tr></table>&nbsp;
<a href="#editableslider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_EditableSlider_DefaultValue">DefaultValue</a></td><td>
Default Editor value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_EditableSlider_DisplayFormat">DisplayFormat</a></td><td>
Display format string</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_EditableSlider_Maximum">Maximum</a></td><td>
Maximal Editor value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_EditableSlider_Minimum">Minimum</a></td><td>
Minimal Editor value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_EditableSlider_Value">Value</a></td><td>
Current Editor value</td></tr></table>&nbsp;
<a href="#editableslider-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Controls_EditableSlider_InitializeComponent">InitializeComponent</a></td><td>
InitializeComponent</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Controls_EditableSlider_SetValue">SetValue</a></td><td>
Same as Value = val, but does not fire the ValueChanged event</td></tr></table>&nbsp;
<a href="#editableslider-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Webmaster442_Applib_Controls_EditableSlider_ValueChanged">ValueChanged</a></td><td>
Event Handler for value Changed event</td></tr></table>&nbsp;
<a href="#editableslider-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_EditableSlider_DefaultValueProperty">DefaultValueProperty</a></td><td>
Default value property</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_EditableSlider_MaximumProperty">MaximumProperty</a></td><td>
Maximum value property</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_EditableSlider_MinimumProperty">MinimumProperty</a></td><td>
Minimum value property</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_EditableSlider_ValueProperty">ValueProperty</a></td><td>
Value property</td></tr></table>&nbsp;
<a href="#editableslider-class">Back to Top</a>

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
<a href="#editableslider-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Controls">Webmaster442.Applib.Controls Namespace</a><br />