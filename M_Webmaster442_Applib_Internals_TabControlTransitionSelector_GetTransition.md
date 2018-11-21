# TabControlTransitionSelector.GetTransition Method 
 

Provides Transition function for the TransitionControl

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Internals">Webmaster442.Applib.Internals</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public override Transition GetTransition(
	Object oldContent,
	Object newContent,
	DependencyObject container
)
```


#### Parameters
&nbsp;<dl><dt>oldContent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />old content stored in the control</dd><dt>newContent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />new content to be presented</dd><dt>container</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />container of the items</dd></dl>

#### Return Value
Type: <a href="T_Webmaster442_Applib_Shaders_Transition_Transition">Transition</a><br />A transitionEffect

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Internals_TabControlTransitionSelector">TabControlTransitionSelector Class</a><br /><a href="N_Webmaster442_Applib_Internals">Webmaster442.Applib.Internals Namespace</a><br />