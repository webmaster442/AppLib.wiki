# ZeroStream Class
 

A Stream that provided a constant zero when readed, and drops all input when written


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Webmaster442.Applib.IO.ZeroStream<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_IO">Webmaster442.Applib.IO</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class ZeroStream : Stream
```

The ZeroStream type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_IO_ZeroStream__ctor">ZeroStream</a></td><td>
Creates a new instance of ZeroStream</td></tr></table>&nbsp;
<a href="#zerostream-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_IO_ZeroStream_CanRead">CanRead</a></td><td>
Returns true
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/0cde30tt" target="_blank">Stream.CanRead</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_IO_ZeroStream_CanSeek">CanSeek</a></td><td>
Returns true
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/23ke5bx8" target="_blank">Stream.CanSeek</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_IO_ZeroStream_CanWrite">CanWrite</a></td><td>
Returns true
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/a83yafhb" target="_blank">Stream.CanWrite</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_IO_ZeroStream_Length">Length</a></td><td>
Constantly returns long.MaxValue
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/s11f0b46" target="_blank">Stream.Length</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Webmaster442_Applib_IO_ZeroStream_Position">Position</a></td><td>
Gets or sets the current position. The current postion is irrelevant.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9936z61" target="_blank">Stream.Position</a>.)</td></tr></table>&nbsp;
<a href="#zerostream-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_IO_ZeroStream_Flush">Flush</a></td><td>
Write all buffers. Irrelevant. Does nothing.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_blank">Stream.Flush()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_IO_ZeroStream_Read">Read</a></td><td>
Read data
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Stream.Read(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_IO_ZeroStream_Seek">Seek</a></td><td>
Seek to position. Irrelevant.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/x3d54zs7" target="_blank">Stream.Seek(Int64, SeekOrigin)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_IO_ZeroStream_SetLength">SetLength</a></td><td>
Irrelevant. Does nothing.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7c2w1ac6" target="_blank">Stream.SetLength(Int64)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_IO_ZeroStream_Write">Write</a></td><td>
Irrelevant. Does nothing.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/xsfehx6h" target="_blank">Stream.Write(Byte[], Int32, Int32)</a>.)</td></tr></table>&nbsp;
<a href="#zerostream-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib_IO">Webmaster442.Applib.IO Namespace</a><br />