# DoubleExtensions.EqualsWithTolerance Method 
 

Compare two doubles with a maximum allowed difference. If differnece is not set, then by default 0.00001 is aplied

**Namespace:**&nbsp;<a href="N_WPFLib_Extensions">WPFLib.Extensions</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool EqualsWithTolerance(
	this double d,
	double other,
	double diff = 1E-05
)
```


#### Parameters
&nbsp;<dl><dt>d</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />double number</dd><dt>other</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />other double number</dd><dt>diff (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />maximum allowed difference.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:WPFLib.Extensions.DoubleExtensions.EqualsWithTolerance(System.Double,System.Double,System.Double)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_WPFLib_Extensions_DoubleExtensions">DoubleExtensions Class</a><br /><a href="N_WPFLib_Extensions">WPFLib.Extensions Namespace</a><br />