# AndConverter.ConvertBack Method 
 

Converts a binding target value to the source binding values.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object[] ConvertBack(
	Object value,
	Type[] targetTypes,
	Object parameter,
	CultureInfo culture
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The value that the binding target produces.</dd><dt>targetTypes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a>[]<br />The array of types to convert to. The array length indicates the number and types of values that are suggested for the method to return.</dd><dt>parameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The converter parameter to use.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to use in the converter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]<br />An array of values that have been converted from the target value back to the source values.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms590760" target="_blank">IMultiValueConverter.ConvertBack(Object, Type[], Object, CultureInfo)</a><br />

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Converters_AndConverter">AndConverter Class</a><br /><a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters Namespace</a><br />