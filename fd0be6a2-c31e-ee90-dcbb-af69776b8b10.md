# ProfileManager.UpdateEffectScripts Method 
 

\[Missing <summary> documentation for "M:Aurora.Settings.ProfileManager.UpdateEffectScripts(System.Collections.Generic.Queue{Aurora.EffectsEngine.EffectLayer},Aurora.Profiles.GameState)"\]

**Namespace:**&nbsp;<a href="a41feb5a-2dd1-5daf-7c66-441e5af88ed0">Aurora.Settings</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public virtual void UpdateEffectScripts(
	Queue<EffectLayer> layers,
	GameState state = null
)
```

**VB**<br />
``` VB
Public Overridable Sub UpdateEffectScripts ( 
	layers As Queue(Of EffectLayer),
	Optional state As GameState = Nothing
)
```

**C++**<br />
``` C++
public:
virtual void UpdateEffectScripts(
	Queue<EffectLayer^>^ layers, 
	GameState^ state = nullptr
)
```

**F#**<br />
``` F#
abstract UpdateEffectScripts : 
        layers : Queue<EffectLayer> * 
        ?state : GameState 
(* Defaults:
        let _state = defaultArg state null
*)
-> unit 
override UpdateEffectScripts : 
        layers : Queue<EffectLayer> * 
        ?state : GameState 
(* Defaults:
        let _state = defaultArg state null
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>layers</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7977ey2c" target="_blank">System.Collections.Generic.Queue</a>(<a href="e82461da-c992-bd9b-092d-43ca6bc8c41b">EffectLayer</a>)<br />\[Missing <param name="layers"/> documentation for "M:Aurora.Settings.ProfileManager.UpdateEffectScripts(System.Collections.Generic.Queue{Aurora.EffectsEngine.EffectLayer},Aurora.Profiles.GameState)"\]</dd><dt>state (Optional)</dt><dd>Type: <a href="ab53721e-1595-a81e-44e3-7199f43b367d">Aurora.Profiles.GameState</a><br />\[Missing <param name="state"/> documentation for "M:Aurora.Settings.ProfileManager.UpdateEffectScripts(System.Collections.Generic.Queue{Aurora.EffectsEngine.EffectLayer},Aurora.Profiles.GameState)"\]</dd></dl>

## See Also


#### Reference
<a href="80c1120e-1273-fa68-75fd-4bc15de18620">ProfileManager Class</a><br /><a href="a41feb5a-2dd1-5daf-7c66-441e5af88ed0">Aurora.Settings Namespace</a><br />