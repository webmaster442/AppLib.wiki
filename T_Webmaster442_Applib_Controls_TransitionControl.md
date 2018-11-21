# TransitionControl Class
 

A Content control with pixel shader transition effects


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms615925" target="_blank">System.Windows.Threading.DispatcherObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">System.Windows.Media.Visual</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms590078" target="_blank">System.Windows.UIElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms602714" target="_blank">System.Windows.FrameworkElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms609826" target="_blank">System.Windows.Controls.Control</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms609797" target="_blank">System.Windows.Controls.ContentControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Controls.TransitionControl<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Controls">Webmaster442.Applib.Controls</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class TransitionControl : ContentControl
```

The TransitionControl type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Controls_TransitionControl__ctor">TransitionControl</a></td><td>
Initializes a new instance of the TransitionControl class</td></tr></table>&nbsp;
<a href="#transitioncontrol-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_TransitionControl_ContentTransitionSelector">ContentTransitionSelector</a></td><td>
Gets or sets the Transition Selector</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_TransitionControl_Duration">Duration</a></td><td>
Gets or sets transition duration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_TransitionControl_EasingFunction">EasingFunction</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/dd431521" target="_blank">IEasingFunction</a> instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Controls_TransitionControl_EnableTransitions">EnableTransitions</a></td><td>
Enables or disables transition effects</td></tr></table>&nbsp;
<a href="#transitioncontrol-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Controls_TransitionControl_OnApplyTemplate">OnApplyTemplate</a></td><td>
Applies XAML template
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms598234" target="_blank">FrameworkElement.OnApplyTemplate()</a>.)</td></tr></table>&nbsp;
<a href="#transitioncontrol-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_TransitionControl_ContentTransitionSelectorProperty">ContentTransitionSelectorProperty</a></td><td>
Dependency property for the TransitionSelector</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_TransitionControl_DurationProperty">DurationProperty</a></td><td>
Dependency property for duration</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_TransitionControl_EasingFunctionProperty">EasingFunctionProperty</a></td><td>
Dependency property for EasingFunction</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Webmaster442_Applib_Controls_TransitionControl_EnableTransitionsProperty">EnableTransitionsProperty</a></td><td>
Dependency property for EnableTransitions</td></tr></table>&nbsp;
<a href="#transitioncontrol-class">Back to Top</a>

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
<a href="#transitioncontrol-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Controls">Webmaster442.Applib.Controls Namespace</a><br />