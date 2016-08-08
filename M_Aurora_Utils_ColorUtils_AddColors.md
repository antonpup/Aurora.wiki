# ColorUtils.AddColors Method 
 

Adds two colors together by using the alpha component of the foreground color

**Namespace:**&nbsp;<a href="N_Aurora_Utils">Aurora.Utils</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public static Color AddColors(
	Color background,
	Color foreground
)
```


#### Parameters
&nbsp;<dl><dt>background</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The background color</dd><dt>foreground</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The foreground color (must have transparency to allow color blending)</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a><br />The sum of two colors

## See Also


#### Reference
<a href="T_Aurora_Utils_ColorUtils">ColorUtils Class</a><br /><a href="N_Aurora_Utils">Aurora.Utils Namespace</a><br />