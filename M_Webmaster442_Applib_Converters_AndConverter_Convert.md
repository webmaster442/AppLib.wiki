# AndConverter.Convert Method 
 

Converts source values to a value for the binding target. The data binding engine calls this method when it propagates the values from source bindings to the binding target.

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object Convert(
	Object[] values,
	Type targetType,
	Object parameter,
	CultureInfo culture
)
```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The array of values that the source bindings in the <a href="http://msdn2.microsoft.com/en-us/library/ms613634" target="_blank">MultiBinding</a> produces. The value <a href="http://msdn2.microsoft.com/en-us/library/ms557397" target="_blank">UnsetValue</a> indicates that the source binding has no value to provide for conversion.</dd><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type of the binding target property.</dd><dt>parameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The converter parameter to use.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to use in the converter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />A converted value.If the method returns a null reference (`Nothing` in Visual Basic), the valid a null reference (`Nothing` in Visual Basic) value is used.A return value of <a href="http://msdn2.microsoft.com/en-us/library/ms589318" target="_blank">DependencyProperty</a>.<a href="http://msdn2.microsoft.com/en-us/library/ms557397" target="_blank">UnsetValue</a> indicates that the converter did not produce a value, and that the binding will use the <a href="http://msdn2.microsoft.com/en-us/library/ms606130" target="_blank">FallbackValue</a> if it is available, or else will use the default value.A return value of <a href="http://msdn2.microsoft.com/en-us/library/ms617928" target="_blank">Binding</a>.<a href="http://msdn2.microsoft.com/en-us/library/ms600506" target="_blank">DoNothing</a> indicates that the binding does not transfer the value or use the <a href="http://msdn2.microsoft.com/en-us/library/ms606130" target="_blank">FallbackValue</a> or the default value.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms590767" target="_blank">IMultiValueConverter.Convert(Object[], Type, Object, CultureInfo)</a><br />

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Converters_AndConverter">AndConverter Class</a><br /><a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters Namespace</a><br />