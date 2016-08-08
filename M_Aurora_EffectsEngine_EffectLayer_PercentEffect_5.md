# EffectLayer.PercentEffect Method (Color, Color, KeySequence, Double, Double, PercentEffectType)
 

Draws a percent effect on the layer bitmap using a KeySequence with solid colors.

**Namespace:**&nbsp;<a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public void PercentEffect(
	Color foregroundColor,
	Color backgroundColor,
	KeySequence sequence,
	double value,
	double total = 1,
	PercentEffectType percentEffectType = PercentEffectType.Progressive
)
```


#### Parameters
&nbsp;<dl><dt>foregroundColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The foreground color, used as a "Progress bar color"</dd><dt>backgroundColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />The background color</dd><dt>sequence</dt><dd>Type: <a href="T_Aurora_Settings_KeySequence">Aurora.Settings.KeySequence</a><br />The sequence of keys that the percent effect will be drawn on</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The current progress value</dd><dt>total (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The maxiumum progress value</dd><dt>percentEffectType (Optional)</dt><dd>Type: <a href="T_Aurora_Settings_PercentEffectType">Aurora.Settings.PercentEffectType</a><br />The percent effect type</dd></dl>

## See Also


#### Reference
<a href="T_Aurora_EffectsEngine_EffectLayer">EffectLayer Class</a><br /><a href="Overload_Aurora_EffectsEngine_EffectLayer_PercentEffect">PercentEffect Overload</a><br /><a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine Namespace</a><br />