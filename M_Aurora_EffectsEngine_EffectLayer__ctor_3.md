# EffectLayer Constructor (String, LayerEffects, LayerEffectConfig, RectangleF)
 

Creates a new instance of the EffectLayer class with a specified layer name. And applies a LayerEffect onto this EffectLayer instance. Using the parameters from LayerEffectConfig and a specified region in RectangleF

**Namespace:**&nbsp;<a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public EffectLayer(
	string name,
	LayerEffects effect,
	LayerEffectConfig effect_config,
	RectangleF rect = null
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A layer name</dd><dt>effect</dt><dd>Type: <a href="T_Aurora_Settings_LayerEffects">Aurora.Settings.LayerEffects</a><br />An enum specifying which LayerEffect to apply</dd><dt>effect_config</dt><dd>Type: LayerEffectConfig<br />Configurations for the LayerEffect</dd><dt>rect (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">System.Drawing.RectangleF</a><br />A rectangle specifying what region to apply effects in</dd></dl>

## See Also


#### Reference
<a href="T_Aurora_EffectsEngine_EffectLayer">EffectLayer Class</a><br /><a href="Overload_Aurora_EffectsEngine_EffectLayer__ctor">EffectLayer Overload</a><br /><a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine Namespace</a><br />