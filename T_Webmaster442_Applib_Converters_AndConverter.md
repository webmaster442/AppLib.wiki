# AndConverter Class
 

Converts multiple bool values to a single bool value. Output will be true, if all the inputs are true.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms618227" target="_blank">System.Windows.Markup.MarkupExtension</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_ConverterBase_1">Webmaster442.Applib.Converters.ConverterBase</a>(AndConverter)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_MultiConverterBase_1">Webmaster442.Applib.Converters.MultiConverterBase</a>(AndConverter)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Converters.AndConverter<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class AndConverter : MultiConverterBase<AndConverter>, 
	IMultiValueConverter
```

The AndConverter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Converters_AndConverter__ctor">AndConverter</a></td><td>
Initializes a new instance of the AndConverter class</td></tr></table>&nbsp;
<a href="#andconverter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Converters_MultiConverterBase_1_CastInput__1">CastInput(TargetType)</a></td><td>
Cast all inputs to a specified type
 (Inherited from <a href="T_Webmaster442_Applib_Converters_MultiConverterBase_1">MultiConverterBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Converters_AndConverter_Convert">Convert</a></td><td>
Converts source values to a value for the binding target. The data binding engine calls this method when it propagates the values from source bindings to the binding target.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Converters_AndConverter_ConvertBack">ConvertBack</a></td><td>
Converts a binding target value to the source binding values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Converters_ConverterBase_1_ProvideValue">ProvideValue</a></td><td>
Returns an object that is provided as the value of the target property for this markup extension
 (Inherited from <a href="T_Webmaster442_Applib_Converters_ConverterBase_1">ConverterBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#andconverter-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters Namespace</a><br />