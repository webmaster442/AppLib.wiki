# XmlHighlighter.Highlight Method 
 

Highlights the text of the current block.

**Namespace:**&nbsp;<a href="N_WPFLib_Controls">WPFLib.Controls</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public int Highlight(
	FormattedText text,
	int previousBlockCode
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms634943" target="_blank">System.Windows.Media.FormattedText</a><br />The text from the current block to highlight</dd><dt>previousBlockCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The code assigned to the previous block, or -1 if there is no previous block</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The current block code

#### Implements
<a href="M_WPFLib_Controls_IHighlighter_Highlight">IHighlighter.Highlight(FormattedText, Int32)</a><br />

## See Also


#### Reference
<a href="T_WPFLib_Controls_XmlHighlighter">XmlHighlighter Class</a><br /><a href="N_WPFLib_Controls">WPFLib.Controls Namespace</a><br />