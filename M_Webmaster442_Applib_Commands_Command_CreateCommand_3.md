# Command.CreateCommand Method (Action, UpdateBindingOnExecute)
 

Cretes a command from an action

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static DelegateCommand CreateCommand(
	Action action,
	UpdateBindingOnExecute state
)
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />Action to transform to command</dd><dt>state</dt><dd>Type: <a href="T_Webmaster442_Applib_Commands_UpdateBindingOnExecute">Webmaster442.Applib.Commands.UpdateBindingOnExecute</a><br />Update binding on execute state</dd></dl>

#### Return Value
Type: <a href="T_Webmaster442_Applib_Commands_DelegateCommand">DelegateCommand</a><br />A new Instance of DelegateCommand

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Commands_Command">Command Class</a><br /><a href="Overload_Webmaster442_Applib_Commands_Command_CreateCommand">CreateCommand Overload</a><br /><a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands Namespace</a><br />