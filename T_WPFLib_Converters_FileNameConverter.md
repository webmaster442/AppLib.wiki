# FileNameConverter Class
 

Converts a full path name to a file name. Internally calls System.IO.Path.GetFileName


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;WPFLib.Converters.FileNameConverter<br />
**Namespace:**&nbsp;<a href="N_WPFLib_Converters">WPFLib.Converters</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ValueConversionAttribute(typeof(long), typeof(string))]
public class FileNameConverter : IValueConverter
```

The FileNameConverter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Converters_FileNameConverter__ctor">FileNameConverter</a></td><td>
Initializes a new instance of the FileNameConverter class</td></tr></table>&nbsp;
<a href="#filenameconverter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Converters_FileNameConverter_Convert">Convert</a></td><td>
Converts a full path to a file name</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Converters_FileNameConverter_ConvertBack">ConvertBack</a></td><td>
Returns the unmodified input</td></tr></table>&nbsp;
<a href="#filenameconverter-class">Back to Top</a>

## See Also


#### Reference
<a href="N_WPFLib_Converters">WPFLib.Converters Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ybf4hsdc" target="_blank">Path.GetFileName(String)</a><br />