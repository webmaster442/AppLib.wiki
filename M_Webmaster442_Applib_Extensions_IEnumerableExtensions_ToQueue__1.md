# IEnumerableExtensions.ToQueue(*T*) Method 
 

Converts an IEnumerable collection to a Queue

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Queue<T> ToQueue<T>(
	this IEnumerable<T> source
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />souce collection</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of items</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/7977ey2c" target="_blank">Queue</a>(*T*)<br />source collection in a Queue

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions Class</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br />