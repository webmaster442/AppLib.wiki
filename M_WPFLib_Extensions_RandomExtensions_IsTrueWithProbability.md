# RandomExtensions.IsTrueWithProbability Method 
 

Checks the random value against given probability.

**Namespace:**&nbsp;<a href="N_WPFLib_Extensions">WPFLib.Extensions</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsTrueWithProbability(
	this Random random,
	double probability
)
```


#### Parameters
&nbsp;<dl><dt>random</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">System.Random</a><br />The variable of Random class type.</dd><dt>probability</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The given probabiliity value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the generated random double value is greater than or equals to the *probability*. Otherwise returns false. The probability of 0 (or less) is always false, while the probability of 1 (or more) is always true.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">Random</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Probability ranges between 0 (impossibility) to 1 (certainty).

## See Also


#### Reference
<a href="T_WPFLib_Extensions_RandomExtensions">RandomExtensions Class</a><br /><a href="N_WPFLib_Extensions">WPFLib.Extensions Namespace</a><br /><a href="M_WPFLib_Extensions_RandomExtensions_ThrowDiceToHit">ThrowDiceToHit method.</a><br />