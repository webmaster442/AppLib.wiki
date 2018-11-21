# DependencyObjectExtensions.FindChild(*T*) Method (DependencyObject, String)
 

Find a Child of a specified type in a container

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T FindChild<T>(
	this DependencyObject parent,
	string childName
)
where T : DependencyObject

```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />Parent container</dd><dt>childName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Child name</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type to search for</dd></dl>

#### Return Value
Type: *T*<br />null, if child not found, otherwise the child

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">DependencyObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions Class</a><br /><a href="Overload_Webmaster442_Applib_Extensions_DependencyObjectExtensions_FindChild">FindChild Overload</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br />