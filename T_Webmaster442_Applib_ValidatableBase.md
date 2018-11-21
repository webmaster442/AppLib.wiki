# ValidatableBase Class
 

A class implementing INotifyPropertyChanged and INotifyDataErrorInfo


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Webmaster442_Applib_BindableBase">Webmaster442.Applib.BindableBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.ValidatableBase<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib">Webmaster442.Applib</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class ValidatableBase : BindableBase, 
	INotifyDataErrorInfo
```

The ValidatableBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase__ctor">ValidatableBase</a></td><td>
Creates a new instance</td></tr></table>&nbsp;
<a href="#validatablebase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_ValidatableBase_HasErrors">HasErrors</a></td><td>
Returns true, if the model has validation errors</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Webmaster442_Applib_ValidatableBase_ValidateOnPropertyChange">ValidateOnPropertyChange</a></td><td>
Trigger validation on property change event</td></tr></table>&nbsp;
<a href="#validatablebase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase_GetErrors">GetErrors</a></td><td>
Get list of errors for a property</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase_OnErrorsChanged">OnErrorsChanged</a></td><td>
Errors changed event invoker</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase_OnPropertyChanged">OnPropertyChanged(Expression(Func(Object)))</a></td><td>
Property changed override with optional validation checking
 (Overrides <a href="M_Webmaster442_Applib_BindableBase_OnPropertyChanged">BindableBase.OnPropertyChanged(Expression(Func(Object)))</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase_OnPropertyChanged_1">OnPropertyChanged(String)</a></td><td>
Property changed override with optional validation checking
 (Overrides <a href="M_Webmaster442_Applib_BindableBase_OnPropertyChanged_1">BindableBase.OnPropertyChanged(String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_BindableBase_SetValue__1">SetValue(T)</a></td><td>
Simplifies property setting code
 (Inherited from <a href="T_Webmaster442_Applib_BindableBase">BindableBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase_Validate">Validate</a></td><td>
Run validation syncronously</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_ValidatableBase_ValidateAsync">ValidateAsync</a></td><td>
Run validation Async</td></tr></table>&nbsp;
<a href="#validatablebase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Webmaster442_Applib_ValidatableBase_ErrorsChanged">ErrorsChanged</a></td><td>
Errors changed event</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Webmaster442_Applib_BindableBase_PropertyChanged">PropertyChanged</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/ms133023" target="_blank">PropertyChanged</a>
 (Inherited from <a href="T_Webmaster442_Applib_BindableBase">BindableBase</a>.)</td></tr></table>&nbsp;
<a href="#validatablebase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Webmaster442_Applib_ValidatableBase__errors">_errors</a></td><td>
Error Container</td></tr></table>&nbsp;
<a href="#validatablebase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib">Webmaster442.Applib Namespace</a><br />