# Dialogs.ShowSerialPortConfigDialog Method 
 

Show a Serial port config dialog

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib_Dialogs">Webmaster442.Applib.Dialogs</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Wpf (in Webmaster442.Applib2.Wpf.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Nullable<bool> ShowSerialPortConfigDialog(
	out SerialPort configuredPort
)
```


#### Parameters
&nbsp;<dl><dt>configuredPort</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/30swa673" target="_blank">System.IO.Ports.SerialPort</a><br />Configured serial port or null</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />true, if the user clicked on the ok button, flase if on the cancel

## See Also


#### Reference
<a href="T_Webmaster442_Applib_Dialogs_Dialogs">Dialogs Class</a><br /><a href="N_Webmaster442_Applib_Dialogs">Webmaster442.Applib.Dialogs Namespace</a><br />