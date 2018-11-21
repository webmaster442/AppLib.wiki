# MultiConverterBase(*T*) Class
 

Base class for Multi valuie converters


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms618227" target="_blank">System.Windows.Markup.MarkupExtension</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_ConverterBase_1">Webmaster442.Applib.Converters.ConverterBase</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Converters.MultiConverterBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_AndConverter">Webmaster442.Applib.Converters.AndConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_OrConverter">Webmaster442.Applib.Converters.OrConverter</a><br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class MultiConverterBase<T> : ConverterBase<T>
where T : new()

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Converter type</dd></dl>&nbsp;
The MultiConverterBase(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Converters_MultiConverterBase_1__ctor">MultiConverterBase(T)</a></td><td>
Initializes a new instance of the MultiConverterBase(T) class</td></tr></table>&nbsp;
<a href="#multiconverterbase(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Converters_MultiConverterBase_1_CastInput__1">CastInput(TargetType)</a></td><td>
Cast all inputs to a specified type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Converters_ConverterBase_1_ProvideValue">ProvideValue</a></td><td>
Returns an object that is provided as the value of the target property for this markup extension
 (Inherited from <a href="T_Webmaster442_Applib_Converters_ConverterBase_1">ConverterBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#multiconverterbase(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters Namespace</a><br />