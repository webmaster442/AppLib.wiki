# SyntaxHighlightBox Class
 

SyntaxHighlightBox


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms615925" target="_blank">System.Windows.Threading.DispatcherObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms589309" target="_blank">System.Windows.DependencyObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms635637" target="_blank">System.Windows.Media.Visual</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms590078" target="_blank">System.Windows.UIElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms602714" target="_blank">System.Windows.FrameworkElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms609826" target="_blank">System.Windows.Controls.Control</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms595286" target="_blank">System.Windows.Controls.Primitives.TextBoxBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms617604" target="_blank">System.Windows.Controls.TextBox</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WPFLib.Controls.SyntaxHighlightBox<br />
**Namespace:**&nbsp;<a href="N_WPFLib_Controls">WPFLib.Controls</a><br />**Assembly:**&nbsp;WPFLib (in WPFLib.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class SyntaxHighlightBox : TextBox, 
	IComponentConnector
```

The SyntaxHighlightBox type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Controls_SyntaxHighlightBox__ctor">SyntaxHighlightBox</a></td><td>
Creates a new instance of SyntaxHighlightBox</td></tr></table>&nbsp;
<a href="#syntaxhighlightbox-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WPFLib_Controls_SyntaxHighlightBox_CurrentHighlighter">CurrentHighlighter</a></td><td>
Gets or sets the current highlighter</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WPFLib_Controls_SyntaxHighlightBox_IsLineNumbersMarginVisible">IsLineNumbersMarginVisible</a></td><td>
Gets or sets wheather line numbers are visible or not</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WPFLib_Controls_SyntaxHighlightBox_LineHeight">LineHeight</a></td><td>
Gets or sets line height</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WPFLib_Controls_SyntaxHighlightBox_MaxLineCountInBlock">MaxLineCountInBlock</a></td><td>
Gets or sets maximum line count in block</td></tr></table>&nbsp;
<a href="#syntaxhighlightbox-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Controls_SyntaxHighlightBox_GetIndexOfFirstVisibleLine">GetIndexOfFirstVisibleLine</a></td><td>
Returns the index of the first visible text line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Controls_SyntaxHighlightBox_GetIndexOfLastVisibleLine">GetIndexOfLastVisibleLine</a></td><td>
Returns the index of the last visible text line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WPFLib_Controls_SyntaxHighlightBox_InitializeComponent">InitializeComponent</a></td><td>
InitializeComponent</td></tr></table>&nbsp;
<a href="#syntaxhighlightbox-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_WPFLib_Controls_SyntaxHighlightBox_IsLineNumbersMarginVisibleProperty">IsLineNumbersMarginVisibleProperty</a></td><td>
Dependency property for IsLineNumbersMarginVisible</td></tr></table>&nbsp;
<a href="#syntaxhighlightbox-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WPFLib_Extensions_DependencyObjectExtensions_FindChild__1">FindChild(T)</a></td><td>
Find a Child of a specified type in a container
 (Defined by <a href="T_WPFLib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WPFLib_Extensions_DependencyObjectExtensions_FindChildren__1">FindChildren(T)</a></td><td>
Finds all children of a specified type in a container
 (Defined by <a href="T_WPFLib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WPFLib_Extensions_DependencyObjectExtensions_GetChildObjects">GetChildObjects</a></td><td>
Get all children objects of a container
 (Defined by <a href="T_WPFLib_Extensions_DependencyObjectExtensions">DependencyObjectExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_WPFLib_Extensions_FrameWorkElementExtensions_Render">Render</a></td><td>
Renders a FrameworkElement into a RenderTargetBitmap, which is then bindable
 (Defined by <a href="T_WPFLib_Extensions_FrameWorkElementExtensions">FrameWorkElementExtensions</a>.)</td></tr></table>&nbsp;
<a href="#syntaxhighlightbox-class">Back to Top</a>

## See Also


#### Reference
<a href="N_WPFLib_Controls">WPFLib.Controls Namespace</a><br />