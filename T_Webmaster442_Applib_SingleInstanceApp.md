# SingleInstanceApp Class
 

A Signle Instance application helper


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Webmaster442.Applib.SingleInstanceApp<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib">Webmaster442.Applib</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class SingleInstanceApp : IDisposable
```

The SingleInstanceApp type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_SingleInstanceApp__ctor">SingleInstanceApp</a></td><td>
Creates a new single instance app</td></tr></table>&nbsp;
<a href="#singleinstanceapp-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_SingleInstanceApp_IsFirstInstance">IsFirstInstance</a></td><td>
Returns true, if the current app is the first started instance</td></tr></table>&nbsp;
<a href="#singleinstanceapp-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_SingleInstanceApp_Close">Close</a></td><td>
Close the App</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_SingleInstanceApp_Dispose">Dispose</a></td><td>
Dispose fields</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_SingleInstanceApp_SubmitParameters">SubmitParameters</a></td><td>
Submints recieved command line parameters to an allready running instance of the app</td></tr></table>&nbsp;
<a href="#singleinstanceapp-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Webmaster442_Applib_SingleInstanceApp_CommandLineArgumentsRecieved">CommandLineArgumentsRecieved</a></td><td>
Event that occures when command line parameter are available for processing</td></tr></table>&nbsp;
<a href="#singleinstanceapp-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib">Webmaster442.Applib Namespace</a><br />