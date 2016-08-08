# EffectLayer Class
 

A class representing a bitmap layer for effects


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Aurora.EffectsEngine.EffectLayer<br />
**Namespace:**&nbsp;<a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public class EffectLayer : IDisposable
```

The EffectLayer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer__ctor">EffectLayer()</a></td><td>
Creates a new instance of the EffectLayer class with default parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer__ctor_2">EffectLayer(String)</a></td><td>
Creates a new instance of the EffectLayer class with a specified layer name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer__ctor_1">EffectLayer(EffectLayer)</a></td><td>
A copy constructor, Creates a new instance of the EffectLayer class from another EffectLayer instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer__ctor_4">EffectLayer(String, Color)</a></td><td>
Creates a new instance of the EffectLayer class with a specified layer name. And fills the layer bitmap with a specified color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer__ctor_3">EffectLayer(String, LayerEffects, LayerEffectConfig, RectangleF)</a></td><td>
Creates a new instance of the EffectLayer class with a specified layer name. And applies a LayerEffect onto this EffectLayer instance. Using the parameters from LayerEffectConfig and a specified region in RectangleF</td></tr></table>&nbsp;
<a href="#effectlayer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_AddPostFunction">AddPostFunction</a></td><td>
Adds a post function to the EffectLayer, to be executed at render time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Dispose">Dispose</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_DrawColorZones">DrawColorZones</a></td><td>
Draws ColorZones on the layer bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_DrawFreeForm">DrawFreeForm</a></td><td>
Draws a FreeFormObject on the layer bitmap using a specified color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Fill">Fill(Brush)</a></td><td>
Fills the entire bitmap of the EffectLayer with a specified brush.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Fill_1">Fill(Color)</a></td><td>
Fills the entire bitmap of the EffectLayer with a specified color.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Get">Get(DeviceKeys)</a></td><td>
Retrieves a color of the specified DeviceKeys key from the bitmap</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Get_1">Get(Int32, Int32)</a></td><td>
Retrieves a color of the specified X and Y coordinate on the bitmap</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_GetBitmap">GetBitmap</a></td><td>
Get the current layer bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_GetGraphics">GetGraphics</a></td><td>
Get an instance of Drawing.Graphics, to allow drawing on the bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_PercentEffect">PercentEffect(ColorSpectrum, DeviceKeys[], Double, Double, PercentEffectType)</a></td><td>
Draws a percent effect on the layer bitmap using DeviceKeys keys and a ColorSpectrum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_PercentEffect_1">PercentEffect(ColorSpectrum, FreeFormObject, Double, Double, PercentEffectType)</a></td><td>
Draws a percent effect on the layer bitmap using a FreeFormObject and a ColorSpectrum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_PercentEffect_2">PercentEffect(ColorSpectrum, KeySequence, Double, Double, PercentEffectType)</a></td><td>
Draws a percent effect on the layer bitmap using a KeySequence and a ColorSpectrum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_PercentEffect_3">PercentEffect(Color, Color, DeviceKeys[], Double, Double, PercentEffectType)</a></td><td>
Draws a percent effect on the layer bitmap using an array of DeviceKeys keys and solid colors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_PercentEffect_4">PercentEffect(Color, Color, FreeFormObject, Double, Double, PercentEffectType)</a></td><td>
Draws a percent effect on the layer bitmap using a FreeFormObject and solid colors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_PercentEffect_5">PercentEffect(Color, Color, KeySequence, Double, Double, PercentEffectType)</a></td><td>
Draws a percent effect on the layer bitmap using a KeySequence with solid colors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_RenderLayer">RenderLayer</a></td><td>
Renders the post functions onto the layer bitmap.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Set">Set(DeviceKeys, Color)</a></td><td>
Sets a specific Devices.DeviceKeys on the bitmap with a specified color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Set_1">Set(KeySequence, Color)</a></td><td>
Sets a specific KeySequence on the bitmap with a specified color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_Set_2">Set(Int32, Int32, Color)</a></td><td>
Sets a specific coordinate on the bitmap with a specified color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_ToString">ToString</a></td><td>
Returns the layer name
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#effectlayer-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_op_Addition">Addition</a></td><td>
+ Operator, sums two EffectLayer together.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Aurora_EffectsEngine_EffectLayer_op_Multiply">Multiply</a></td><td>
* Operator, Multiplies an EffectLayer by a double, adjusting opacity and color of the layer bitmap.</td></tr></table>&nbsp;
<a href="#effectlayer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine Namespace</a><br />