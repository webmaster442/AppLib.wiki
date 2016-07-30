# RandomExtensions.ThrowDice Method 
 

"Throws" a virtual dice and returns the value of its uppermost side.

**Namespace:**&nbsp;<a href="N_WPFLib_Extensions">WPFLib.Extensions</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static int ThrowDice(
	this Random random,
	int sideCount = 6
)
```


#### Parameters
&nbsp;<dl><dt>random</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">System.Random</a><br />The variable of Random class type.</dd><dt>sideCount (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of the dice sides. Could be omitted (default value is six).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Returns random integer from 1 to *sideCount* or 0 if provided with not valid (non-positive) value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">Random</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
A virtual dice consists of *sideCount* number of sides. The sides are numbered from 1 to *sideCount*.

## See Also


#### Reference
<a href="T_WPFLib_Extensions_RandomExtensions">RandomExtensions Class</a><br /><a href="N_WPFLib_Extensions">WPFLib.Extensions Namespace</a><br />