# ViewModel(*ViewType*) Class
 

View Model Implementation class


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Webmaster442_Applib_BindableBase">Webmaster442.Applib.BindableBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_ViewModel">Webmaster442.Applib.ViewModel</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.ViewModel(ViewType)<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib">Webmaster442.Applib</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class ViewModel<ViewType> : ViewModel
where ViewType : IView

```


#### Type Parameters
&nbsp;<dl><dt>ViewType</dt><dd>View Type</dd></dl>&nbsp;
The ViewModel(ViewType) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_ViewModel_1__ctor">ViewModel(ViewType)</a></td><td>
Creates a new instance of the ViewModel</td></tr></table>&nbsp;
<a href="#viewmodel(*viewtype*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_ViewModel_1_View">View</a></td><td>
View</td></tr></table>&nbsp;
<a href="#viewmodel(*viewtype*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_BindableBase_OnPropertyChanged">OnPropertyChanged(Expression(Func(Object)))</a></td><td>
Fires the PropertyChanged event
 (Inherited from <a href="T_Webmaster442_Applib_BindableBase">BindableBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_BindableBase_OnPropertyChanged_1">OnPropertyChanged(String)</a></td><td>
Fires the PropertyChanged event
 (Inherited from <a href="T_Webmaster442_Applib_BindableBase">BindableBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_BindableBase_SetValue__1">SetValue(T)</a></td><td>
Simplifies property setting code
 (Inherited from <a href="T_Webmaster442_Applib_BindableBase">BindableBase</a>.)</td></tr></table>&nbsp;
<a href="#viewmodel(*viewtype*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Webmaster442_Applib_BindableBase_PropertyChanged">PropertyChanged</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/ms133023" target="_blank">PropertyChanged</a>
 (Inherited from <a href="T_Webmaster442_Applib_BindableBase">BindableBase</a>.)</td></tr></table>&nbsp;
<a href="#viewmodel(*viewtype*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib">Webmaster442.Applib Namespace</a><br />