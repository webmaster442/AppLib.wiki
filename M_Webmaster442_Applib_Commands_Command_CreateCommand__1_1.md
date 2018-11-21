# Command.CreateCommand(*T*) Method (Action(*T*), Func(Boolean))
 

Cretes a command from an action and a can do action

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static DelegateCommand<T> CreateCommand<T>(
	Action<T> action,
	Func<bool> canDoAction
)

```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*T*)<br />Action to transform to command</dd><dt>canDoAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />can do action</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Webmaster442.Applib.Commands.Command.CreateCommand``1(System.Action{``0},System.Func{System.Boolean})"\]</dd></dl>

#### Return Value
Type: <a href="T_Webmaster442_Applib_Commands_DelegateCommand_1">DelegateCommand</a>(*T*)<br />A new Instance of DelegateCommand

#### Return Value
Type: <a href="T_Webmaster442_Applib_Commands_DelegateCommand_1">DelegateCommand</a>(*T*)<br />A new Instance of DelegateCommand

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Commands_Command">Command Class</a><br /><a href="Overload_Webmaster442_Applib_Commands_Command_CreateCommand">CreateCommand Overload</a><br /><a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands Namespace</a><br />