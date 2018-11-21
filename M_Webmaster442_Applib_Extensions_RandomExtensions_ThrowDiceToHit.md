# RandomExtensions.ThrowDiceToHit Method 
 

"Throws" a virtual dice and returns true if the value of its uppermost side is greater than or equals to the target value.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool ThrowDiceToHit(
	this Random random,
	int sideCount,
	int minHit
)
```


#### Parameters
&nbsp;<dl><dt>random</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">System.Random</a><br />The variable of Random class type.</dd><dt>sideCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of the dice sides.</dd><dt>minHit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The target minimum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the value of the uppermost side of the thrown dice is greater than or equals to the *minHit*. Otherwise returns false.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">Random</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
A virtual dice consists of *sideCount* number of sides. The sides are numbered from 1 to *sideCount*.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_RandomExtensions">RandomExtensions Class</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br /><a href="M_Webmaster442_Applib_Extensions_RandomExtensions_ThrowDice">ThrowDice method.</a><br />