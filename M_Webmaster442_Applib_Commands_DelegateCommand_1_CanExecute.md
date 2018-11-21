# DelegateCommand(*T*).CanExecute Method 
 

The method that determines whether the command can execute in its current state.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool CanExecute(
	Object parameter
)
```


#### Parameters
&nbsp;<dl><dt>parameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Data used by the command. If the command does not require data to be passed, this object can be set to null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this command can be executed; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms604093" target="_blank">ICommand.CanExecute(Object)</a><br />

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Commands_DelegateCommand_1">DelegateCommand(T) Class</a><br /><a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands Namespace</a><br />