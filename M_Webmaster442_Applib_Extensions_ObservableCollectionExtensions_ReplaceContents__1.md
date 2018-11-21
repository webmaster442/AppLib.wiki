# ObservableCollectionExtensions.ReplaceContents(*T*) Method 
 

Replace ObservableCollection items with items in enumerable

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void ReplaceContents<T>(
	this ObservableCollection<T> collection,
	IEnumerable<T> items
)

```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms668604" target="_blank">System.Collections.ObjectModel.ObservableCollection</a>(*T*)<br />Collection to update</dd><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />items to add</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of items</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ms668604" target="_blank">ObservableCollection</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_ObservableCollectionExtensions">ObservableCollectionExtensions Class</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br />