# DelegateCommand Constructor (Action(Object), Predicate(Object), UpdateBindingOnExecute)
 

Creates a new instance of DelegateCommand

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public DelegateCommand(
	Action<Object> action,
	Predicate<Object> canExecute,
	UpdateBindingOnExecute state
)
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />Action to execute</dd><dt>canExecute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />Can Execute function</dd><dt>state</dt><dd>Type: <a href="T_Webmaster442_Applib_Commands_UpdateBindingOnExecute">Webmaster442.Applib.Commands.UpdateBindingOnExecute</a><br />Update binding on execute state</dd></dl>

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Commands_DelegateCommand">DelegateCommand Class</a><br /><a href="Overload_Webmaster442_Applib_Commands_DelegateCommand__ctor">DelegateCommand Overload</a><br /><a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands Namespace</a><br />