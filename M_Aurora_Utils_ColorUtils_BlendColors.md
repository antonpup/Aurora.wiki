# ColorUtils.BlendColors Method 
 

Blends two colors together by a specified amount

**Namespace:**&nbsp;<a href="N_Aurora_Utils">Aurora.Utils</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public static Color BlendColors(
	Color background,
	Color foreground,
	double percent
)
```


#### Parameters
&nbsp;<dl><dt>background</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The background color (When percent is at 0.0D, only this color is shown)</dd><dt>foreground</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The foreground color (When percent is at 1.0D, only this color is shown)</dd><dt>percent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The blending percent value</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a><br />The blended color

## See Also


#### Reference
<a href="T_Aurora_Utils_ColorUtils">ColorUtils Class</a><br /><a href="N_Aurora_Utils">Aurora.Utils Namespace</a><br />