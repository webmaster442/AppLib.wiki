# DoubleExtensions.GetPercentage Method 
 

Get a certain percentage of the specified number.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static double GetPercentage(
	this double value,
	uint percentage
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The number to get the percentage of.</dd><dt>percentage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The percentage of the specified number to get. If value > 100, then it's conscidered as 100 percent</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The actual specified percentage of the specified number.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_DoubleExtensions">DoubleExtensions Class</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br />