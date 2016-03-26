# NegateConverter.ConvertBack Method 
 

Converts a bool value to it's negated version

**Namespace:**&nbsp;<a href="N_WPFLib_Converters">WPFLib.Converters</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object ConvertBack(
	Object value,
	Type targetType,
	Object parameter,
	CultureInfo culture
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The value produced by the binding source.</dd><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type of the binding target property.</dd><dt>parameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The converter parameter to use.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to use in the converter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />negated version of value, null if value is null

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms590768" target="_blank">IValueConverter.ConvertBack(Object, Type, Object, CultureInfo)</a><br />

## See Also


#### Reference
<a href="T_WPFLib_Converters_NegateConverter">NegateConverter Class</a><br /><a href="N_WPFLib_Converters">WPFLib.Converters Namespace</a><br />