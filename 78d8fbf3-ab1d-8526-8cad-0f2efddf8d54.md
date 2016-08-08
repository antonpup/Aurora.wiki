# ColorSpectrum.GetColorAt Method 
 

Retrieves the color from the ColorSpectrum at a specified position.

**Namespace:**&nbsp;<a href="3502bb67-bafc-54a3-9181-597c8e9e6101">Aurora.EffectsEngine</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public Color GetColorAt(
	float position,
	float max_position = 1f
)
```

**VB**<br />
``` VB
Public Function GetColorAt ( 
	position As Single,
	Optional max_position As Single = 1F
) As Color
```

**C++**<br />
``` C++
public:
Color GetColorAt(
	float position, 
	float max_position = 1f
)
```

**F#**<br />
``` F#
member GetColorAt : 
        position : float32 * 
        ?max_position : float32 
(* Defaults:
        let _max_position = defaultArg max_position 1f
*)
-> Color 

```


#### Parameters
&nbsp;<dl><dt>position</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The position value of range</dd><dt>max_position (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The maxiumum position value, used to calculate a value in [0.0f , 1.0f] range</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a><br />The color

## See Also


#### Reference
<a href="393a4d82-b68c-98c3-fe9c-33933257368a">ColorSpectrum Class</a><br /><a href="3502bb67-bafc-54a3-9181-597c8e9e6101">Aurora.EffectsEngine Namespace</a><br />