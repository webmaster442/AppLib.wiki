# RandomExtensions.NextDate Method 
 

Returns a random date part of DateTime value that is within a specified range.

**Namespace:**&nbsp;<a href="N_WPFLib_Extensions">WPFLib.Extensions</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static DateTime NextDate(
	this Random random,
	Nullable<DateTime> minValue = null,
	Nullable<DateTime> maxValue = null
)
```


#### Parameters
&nbsp;<dl><dt>random</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">System.Random</a><br />The variable of Random class type.</dd><dt>minValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />The inclusive lower bound of the random number returned.</dd><dt>maxValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />The exclusive upper bound of the random number returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />\[Missing <returns> documentation for "M:WPFLib.Extensions.RandomExtensions.NextDate(System.Random,System.Nullable{System.DateTime},System.Nullable{System.DateTime})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">Random</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
*minValue* and *maxValue* are indicating the boundaries of the range. The time parts of these parameters are ignored. The lower bound could be greater than the upper, in which case they are simply swapped. Also, the bounds could be omitted.

## See Also


#### Reference
<a href="T_WPFLib_Extensions_RandomExtensions">RandomExtensions Class</a><br /><a href="N_WPFLib_Extensions">WPFLib.Extensions Namespace</a><br />