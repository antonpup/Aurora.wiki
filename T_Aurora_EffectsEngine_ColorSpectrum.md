# ColorSpectrum Class
 

A class that represents a spectrum of colors. After creating an instance, you can then retrieve a blended color within a range of [0.0f, 1.0f].


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Aurora.EffectsEngine.ColorSpectrum<br />
**Namespace:**&nbsp;<a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public class ColorSpectrum
```

The ColorSpectrum type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum__ctor">ColorSpectrum()</a></td><td>
Creates a default ColorSpectrum instance with red color on either end.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum__ctor_2">ColorSpectrum(Color)</a></td><td>
Creates a ColorSpectrum instance with a specified color on either end.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum__ctor_4">ColorSpectrum(Color[])</a></td><td>
Creates a ColorSpectrum instance with equidistant colors from the passed array of colors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum__ctor_1">ColorSpectrum(ColorSpectrum)</a></td><td>
Copy constructor, Creates a new ColorSpectrum instance with data from the passed ColorSpectrum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum__ctor_3">ColorSpectrum(Color, Color)</a></td><td>
Creates a ColorSpectrum instance with a start color on one end, and end color on the other end.</td></tr></table>&nbsp;
<a href="#colorspectrum-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum_Flip">Flip</a></td><td>
Reverses the colors and their positions of the ColorSpectrum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum_GetColorAt">GetColorAt</a></td><td>
Retrieves the color from the ColorSpectrum at a specified position.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum_SetColorAt">SetColorAt</a></td><td>
Adds a new color or sets an existing color at a specified position.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum_Shift">Shift</a></td><td>
Shifts the internal position counter by a specified amount.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_EffectsEngine_ColorSpectrum_ToLinearGradient">ToLinearGradient</a></td><td>
Converts the instance of ColorSpectrum into a LinearGradientBrush</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#colorspectrum-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Aurora_EffectsEngine_ColorSpectrum_Rainbow">Rainbow</a></td><td>
A predefined rainbow ColorSpectrum</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Aurora_EffectsEngine_ColorSpectrum_RainbowLoop">RainbowLoop</a></td><td>
A predefined seamless rainbow ColorSpectrum</td></tr></table>&nbsp;
<a href="#colorspectrum-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aurora_EffectsEngine">Aurora.EffectsEngine Namespace</a><br />