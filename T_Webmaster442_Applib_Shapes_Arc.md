# Arc Class
 

Represents an arc


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms615925" target="_blank">System.Windows.Threading.DispatcherObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">System.Windows.Media.Visual</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms590078" target="_blank">System.Windows.UIElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms602714" target="_blank">System.Windows.FrameworkElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms615900" target="_blank">System.Windows.Shapes.Shape</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Shapes.Arc<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Shapes">Webmaster442.Applib.Shapes</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class Arc : Shape
```

The Arc type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Shapes_Arc__ctor">Arc</a></td><td>
Initializes a new instance of the Arc class</td></tr></table>&nbsp;
<a href="#arc-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Webmaster442_Applib_Shapes_Arc_DefiningGeometry">DefiningGeometry</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms605416" target="_blank">Shape.DefiningGeometry</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Shapes_Arc_Direction">Direction</a></td><td>
This controls whether or not the progress bar goes clockwise or counterclockwise</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Shapes_Arc_EndAngle">EndAngle</a></td><td>
End Angle</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Shapes_Arc_OriginRotationDegrees">OriginRotationDegrees</a></td><td>
rotate the start/endpoint of the arc a certain number of degree in the direction ie. if you wanted it to be at 12:00 that would be 270 Clockwise or 90 counterclockwise</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Shapes_Arc_StartAngle">StartAngle</a></td><td>
Starting angle</td></tr></table>&nbsp;
<a href="#arc-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Shapes_Arc_OnRender">OnRender</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms591164" target="_blank">Shape.OnRender(DrawingContext)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_Webmaster442_Applib_Shapes_Arc_UpdateArc">UpdateArc</a></td><td>
Event handler for render affecting properties</td></tr></table>&nbsp;
<a href="#arc-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Shapes_Arc_DirectionProperty">DirectionProperty</a></td><td>
Depenedency property for Direction</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Shapes_Arc_EndAngleProperty">EndAngleProperty</a></td><td>
Dependency property for end angle</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Shapes_Arc_OriginRotationDegreesProperty">OriginRotationDegreesProperty</a></td><td>
Dependency property for OriginRotationDegrees</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Shapes_Arc_StartAngleProperty">StartAngleProperty</a></td><td>
Dependency property for start angle</td></tr></table>&nbsp;
<a href="#arc-class">Back to Top</a>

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
<a href="#arc-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Shapes">Webmaster442.Applib.Shapes Namespace</a><br />