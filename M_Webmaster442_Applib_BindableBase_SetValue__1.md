# BindableBase.SetValue(*T*) Method 
 

Simplifies property setting code

**Namespace:**&nbsp;<a href="N_Webmaster442_Applib">Webmaster442.Applib</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.MVVM (in Webmaster442.Applib2.MVVM.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual bool SetValue<T>(
	ref T storage,
	T value,
	[CallerMemberNameAttribute] string propertyName = ""
)

```


#### Parameters
&nbsp;<dl><dt>storage</dt><dd>Type: *T*<br />private variable to store property value</dd><dt>value</dt><dd>Type: *T*<br />new porperty value</dd><dt>propertyName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />property name. Don't need to pass, uses caller member name</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>type of proprerty</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true, if property was set to new value

## See Also


#### Reference
<a href="T_Webmaster442_Applib_BindableBase">BindableBase Class</a><br /><a href="N_Webmaster442_Applib">Webmaster442.Applib Namespace</a><br />