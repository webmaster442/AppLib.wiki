# RandomExtensions.NextItemOrDefault(*T*) Method (Random, IList(*T*), Double, *T*)
 

Checks the random value against given probability and returns a random element of the list if check is passed.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T NextItemOrDefault<T>(
	this Random random,
	IList<T> list,
	double probability,
	T failureReturn = null
)

```


#### Parameters
&nbsp;<dl><dt>random</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">System.Random</a><br />The variable of Random class type.</dd><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*T*)<br />The list of some items.</dd><dt>probability</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The given probabiliity value.</dd><dt>failureReturn (Optional)</dt><dd>Type: *T*<br />The optional value that is returned in case of failing to throw the target minimum.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The element type of the list.</dd></dl>

#### Return Value
Type: *T*<br />Returns a random element of the *list* if probability check is passed. Otherwise returns the *failureReturn* (or default) value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">Random</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Probability lies within 0 to 1 range.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_RandomExtensions">RandomExtensions Class</a><br /><a href="Overload_Webmaster442_Applib_Extensions_RandomExtensions_NextItemOrDefault">NextItemOrDefault Overload</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br /><a href="M_Webmaster442_Applib_Extensions_RandomExtensions_IsTrueWithProbability">WithProbabilityOf method.</a><br /><a href="M_Webmaster442_Applib_Extensions_RandomExtensions_NextItem__1">NextItem method.</a><br />