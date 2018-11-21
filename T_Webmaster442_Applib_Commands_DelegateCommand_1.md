# DelegateCommand(*T*) Class
 

A Delegate command implementation


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Webmaster442.Applib.Commands.DelegateCommand(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Commands_DelegateCommand">Webmaster442.Applib.Commands.DelegateCommand</a><br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class DelegateCommand<T> : ICommand

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:Webmaster442.Applib.Commands.DelegateCommand`1"\]</dd></dl>&nbsp;
The DelegateCommand(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Commands_DelegateCommand_1__ctor">DelegateCommand(T)(Action(T))</a></td><td>
Creates a new Instance of DelegateCommand</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Commands_DelegateCommand_1__ctor_1">DelegateCommand(T)(Action(T), Predicate(T))</a></td><td>
Creates a new Instance of DelegateCommand</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Commands_DelegateCommand_1__ctor_2">DelegateCommand(T)(Action(T), Predicate(T), UpdateBindingOnExecute)</a></td><td>
Creates a new Instance of DelegateCommand</td></tr></table>&nbsp;
<a href="#delegatecommand(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Webmaster442_Applib_Commands_DelegateCommand_1_ExecuteWithNullParameter">ExecuteWithNullParameter</a></td><td>
Execute if parameter is null?</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_Commands_DelegateCommand_1_UpdateOnExecute">UpdateOnExecute</a></td><td>
Gets or sets wheather the binding of the focused element uppon firing the command should be updated</td></tr></table>&nbsp;
<a href="#delegatecommand(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Commands_DelegateCommand_1_CanExecute">CanExecute</a></td><td>
The method that determines whether the command can execute in its current state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Commands_DelegateCommand_1_Execute">Execute</a></td><td>
The method to be called when the command is invoked.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Commands_DelegateCommand_1_OnCanExecuteChanged">OnCanExecuteChanged</a></td><td>
This method is used to walk the delegate chain and well WPF that our command execution status has changed.</td></tr></table>&nbsp;
<a href="#delegatecommand(*t*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Webmaster442_Applib_Commands_DelegateCommand_1_CanExecuteChanged">CanExecuteChanged</a></td><td>
Occurs when changes occur that affect whether or not the command should execute.</td></tr></table>&nbsp;
<a href="#delegatecommand(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Commands">Webmaster442.Applib.Commands Namespace</a><br />