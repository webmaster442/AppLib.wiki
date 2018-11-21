# ConverterBase(*T*) Class
 

Base for converters to be usesd as Markup extensions


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms618227" target="_blank">System.Windows.Markup.MarkupExtension</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.Converters.ConverterBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_BoolToVisibilityConverter">Webmaster442.Applib.Converters.BoolToVisibilityConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_MultiConverterBase_1">Webmaster442.Applib.Converters.MultiConverterBase(T)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_NegateConverter">Webmaster442.Applib.Converters.NegateConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_NullToVisibilityConverter">Webmaster442.Applib.Converters.NullToVisibilityConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Webmaster442_Applib_Converters_VisibilityToBoolConverter">Webmaster442.Applib.Converters.VisibilityToBoolConverter</a><br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class ConverterBase<T> : MarkupExtension
where T : new()

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:Webmaster442.Applib.Converters.ConverterBase`1"\]</dd></dl>&nbsp;
The ConverterBase(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_Converters_ConverterBase_1__ctor">ConverterBase(T)</a></td><td>
Initializes a new instance of the ConverterBase(T) class</td></tr></table>&nbsp;
<a href="#converterbase(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_Converters_ConverterBase_1_ProvideValue">ProvideValue</a></td><td>
Returns an object that is provided as the value of the target property for this markup extension
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms590291" target="_blank">MarkupExtension.ProvideValue(IServiceProvider)</a>.)</td></tr></table>&nbsp;
<a href="#converterbase(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_Converters">Webmaster442.Applib.Converters Namespace</a><br />