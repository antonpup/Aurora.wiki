# EffectLayer Constructor (String, LayerEffects, LayerEffectConfig, RectangleF)
 

Creates a new instance of the EffectLayer class with a specified layer name. And applies a LayerEffect onto this EffectLayer instance. Using the parameters from LayerEffectConfig and a specified region in RectangleF

**Namespace:**&nbsp;<a href="3502bb67-bafc-54a3-9181-597c8e9e6101">Aurora.EffectsEngine</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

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

**VB**<br />
``` VB
Public Sub New ( 
	name As String,
	effect As LayerEffects,
	effect_config As LayerEffectConfig,
	Optional rect As RectangleF = Nothing
)
```

**C++**<br />
``` C++
public:
EffectLayer(
	String^ name, 
	LayerEffects effect, 
	LayerEffectConfig^ effect_config, 
	RectangleF rect = nullptr
)
```

**F#**<br />
``` F#
new : 
        name : string * 
        effect : LayerEffects * 
        effect_config : LayerEffectConfig * 
        ?rect : RectangleF 
(* Defaults:
        let _rect = defaultArg rect null
*)
-> EffectLayer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A layer name</dd><dt>effect</dt><dd>Type: <a href="5d828790-f432-0fa5-7461-763bd18f5a0a">Aurora.Settings.LayerEffects</a><br />An enum specifying which LayerEffect to apply</dd><dt>effect_config</dt><dd>Type: <a href="77811c53-c56f-2f3b-505a-4a6e6fefac0c">Aurora.Settings.LayerEffectConfig</a><br />Configurations for the LayerEffect</dd><dt>rect (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">System.Drawing.RectangleF</a><br />A rectangle specifying what region to apply effects in</dd></dl>

## See Also


#### Reference
<a href="e82461da-c992-bd9b-092d-43ca6bc8c41b">EffectLayer Class</a><br /><a href="efa3e460-e3c0-08bc-e07e-c25c2a4e3172">EffectLayer Overload</a><br /><a href="3502bb67-bafc-54a3-9181-597c8e9e6101">Aurora.EffectsEngine Namespace</a><br />