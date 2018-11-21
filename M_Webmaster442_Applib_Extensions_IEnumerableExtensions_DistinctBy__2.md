# IEnumerableExtensions.DistinctBy(*TSource*, *TKey*) Method 
 

Returns all distinct elements of the given source, where "distinctness" is determined via a projection and the specified comparer for the projected type.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TSource> DistinctBy<TSource, TKey>(
	this IEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	IEqualityComparer<TKey> comparer = null
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Source sequence</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />Projection for determining "distinctness"</dd><dt>comparer (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The equality comparer to use to determine whether or not keys are equal. If null, the default equality comparer for `TSource` is used.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Type of the source sequence</dd><dt>TKey</dt><dd>Type of the projected element</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*)<br />A sequence consisting of distinct elements from the source sequence, comparing them by the specified key projection.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This operator uses deferred execution and streams the results, although a set of already-seen keys is retained. If a key is seen multiple times, only the first element with that key is returned.

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions Class</a><br /><a href="N_Webmaster442_Applib_Extensions">Webmaster442.Applib.Extensions Namespace</a><br />