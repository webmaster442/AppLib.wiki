# DictionaryExtensions.GetValueOrFallback(*Tkey*, *TValue*) Method 
 

Get a value from a dictionary. If value is not present, then the fallback value is returned

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TValue GetValueOrFallback<Tkey, TValue>(
	this Dictionary<Tkey, TValue> dictionary,
	Tkey key,
	TValue fallback
)

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(*Tkey*, *TValue*)<br />dictionary to add to or update</dd><dt>key</dt><dd>Type: *Tkey*<br />key parameter</dd><dt>fallback</dt><dd>Type: *TValue*<br />fallback value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>Tkey</dt><dd>key type</dd><dt>TValue</dt><dd>value type</dd></dl>

#### Return Value
Type: *TValue*<br />\[Missing <returns> documentation for "M:Webmaster442.Applib.Extensions.DictionaryExtensions.GetValueOrFallback``2(System.Collections.Generic.Dictionary{``0,``1},``0,``1)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*Tkey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_DictionaryExtensions">DictionaryExtensions Class</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br />