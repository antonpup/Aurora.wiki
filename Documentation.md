# Aurora

<table>
<tbody>
<tr>
<td><a href="#device">Device</a></td>
<td><a href="#devicekeys">DeviceKeys</a></td>
</tr>
<tr>
<td><a href="#colorspectrum">ColorSpectrum</a></td>
<td><a href="#effectframe">EffectFrame</a></td>
</tr>
<tr>
<td><a href="#effectlayer">EffectLayer</a></td>
<td><a href="#lightevent">LightEvent</a></td>
</tr>
<tr>
<td><a href="#freeformobject">FreeFormObject</a></td>
<td><a href="#freeformtype">FreeFormType</a></td>
</tr>
<tr>
<td><a href="#keysequence">KeySequence</a></td>
<td><a href="#keysequencetype">KeySequenceType</a></td>
</tr>
<tr>
<td><a href="#valueschangedeventhandler">ValuesChangedEventHandler</a></td>
<td><a href="#colorutils">ColorUtils</a></td>
</tr>
</tbody>
</table>


## Device

An interface for a device class.

### GetDeviceDetails

Gets specific details about the device instance.

#### Returns

Details about the device instance

### GetDeviceName

Gets the device name.

#### Returns

Device name

### Initialize

Attempts to initialize the device instance.

#### Returns

A boolean value representing the success of this call

### IsConnected

Gets the connection status of this device instance. [NOT IMPLEMENTED]

#### Returns

A boolean value representing the connection status of this device

### IsInitialized

Gets the initialization status of this device instance.

#### Returns

A boolean value representing the initialization status of this device

### IsKeyboardConnected

Gets the keyboard connection status for this device instance.

#### Returns

A boolean value representing the keyboard connection status of this device

### IsPeripheralConnected

Gets the peripheral connection status for this device instance.

#### Returns

A boolean value representing the peripheral connection status of this device

### Reconnect

Attempts to reconnect the device. [NOT IMPLEMENTED]

#### Returns

A boolean value representing the success of this call

### Reset

Resets the device instance.

### Shutdown

Shuts down the device instance.

### UpdateDevice(keyColors, forced)

Updates the device with a specified color arrangement.

| Name | Description |
| ---- | ----------- |
| keyColors | *System.Collections.Generic.Dictionary{Aurora.Devices.DeviceKeys,System.Drawing.Color}*<br>A dictionary of DeviceKeys their corresponding Colors |
| forced | *System.Boolean*<br>A boolean value indicating whether or not to forcefully update this device |

#### Returns




## DeviceKeys

Enum definition, representing everysingle supported device key

### A

A key

### ADDITIONALLIGHT1

Additional Light 1

### ADDITIONALLIGHT10

Additional Light 10

### ADDITIONALLIGHT2

Additional Light 2

### ADDITIONALLIGHT3

Additional Light 3

### ADDITIONALLIGHT4

Additional Light 4

### ADDITIONALLIGHT5

Additional Light 5

### ADDITIONALLIGHT6

Additional Light 6

### ADDITIONALLIGHT7

Additional Light 7

### ADDITIONALLIGHT8

Additional Light 8

### ADDITIONALLIGHT9

Additional Light 9

### APOSTROPHE

Apostrophe key

### APPLICATION_SELECT

Application Select key

### ARROW_DOWN

Arrow Down key

### ARROW_LEFT

Arrow Left key

### ARROW_RIGHT

Arrow Right key

### ARROW_UP

Arrow Up key

### B

B key

### BACKSLASH

Backslash key

### BACKSLASH_UK

Non-US Backslash key

### BACKSPACE

Backspace key

### BRIGHTNESS_SWITCH

Brightness Switch

### C

C key

### CAPS_LOCK

Caps Lock key

### CLOSE_BRACKET

Close Bracket key

### COMMA

Comma key

### D

D key

### DELETE

Delete key

### DEU_O

Ö (Deutsch) key

### E

E key

### EIGHT

Eight key

### END

End key

### ENTER

Enter key

### EQUALS

Equals key

### ESC

Escape key

### F

F key

### F1

F1 key

### F10

F10 key

### F11

F11 key

### F12

F12 key

### F2

F2 key

### F3

F3 key

### F4

F4 key

### F5

F5 key

### F6

F6 key

### F7

F7 key

### F8

F8 key

### F9

F9 key

### FIVE

Five key

### FN_Key

Function key

### FORWARD_SLASH

Forward Slash key

### FOUR

Four key

### G

G key

### G1

Macrokey 1 key

### G10

Macrokey 10 key

### G11

Macrokey 11 key

### G12

Macrokey 12 key

### G13

Macrokey 13 key

### G14

Macrokey 14 key

### G15

Macrokey 15 key

### G16

Macrokey 16 key

### G17

Macrokey 17 key

### G18

Macrokey 18 key

### G19

Macrokey 19 key

### G2

Macrokey 2 key

### G20

Macrokey 20 key

### G3

Macrokey 3 key

### G4

Macrokey 4 key

### G5

Macrokey 5 key

### G6

Macrokey 6 key

### G7

Macrokey 7 key

### G8

Macrokey 8 key

### G9

Macrokey 9 key

### H

H key

### HASHTAG

Hashtag key

### HOME

Home key

### I

I key

### INSERT

Insert key

### J

J key

### JPN_HALFFULLWIDTH

Half/Full width (Japanese layout) key

### JPN_HENKAN

Conversion (Japanese layout) key

### JPN_HIRAGANA_KATAKANA

Hiragana/Katakana (Japanese layout) key

### JPN_MUHENKAN

Non-conversion (Japanese layout) key

### K

K key

### L

L key

### LEFT_ALT

Left Alt key

### LEFT_CONTROL

Left Control key

### LEFT_SHIFT

Left Shift key

### LEFT_WINDOWS

Left Windows key

### LOCK_SWITCH

Lock Switch

### LOGO

Brand Logo

### LOGO2

Brand Logo #2

### LOGO3

Brand Logo #3

### M

M key

### MEDIA_NEXT

Multimedia Next

### MEDIA_PAUSE

Multimedia Pause

### MEDIA_PLAY

Multimedia Play

### MEDIA_PLAY_PAUSE

Multimedia Play/Pause

### MEDIA_PREVIOUS

Multimedia Previous

### MEDIA_STOP

Multimedia Stop

### MINUS

Minus key

### N

N key

### NINE

Nine key

### NONE

None

### NUM_ASTERISK

Numpad multiply key

### NUM_EIGHT

Numpad eight key

### NUM_ENTER

Numpad enter key

### NUM_FIVE

Numpad five key

### NUM_FOUR

Numpad four key

### NUM_LOCK

Numpad Lock key

### NUM_MINUS

Numpad minus key

### NUM_NINE

Numpad nine key

### NUM_ONE

Numpad one key

### NUM_PERIOD

Numpad period key

### NUM_PLUS

Numpad add key

### NUM_SEVEN

Numpad seven key

### NUM_SIX

Numpad six key

### NUM_SLASH

Numpad divide key

### NUM_THREE

Numpad three key

### NUM_TWO

Numpad two key

### NUM_ZERO

Numpad zero key

### O

O key

### OEM102

OEM 102 key

### OEM5

OEM 5 key

### OEM8

OEM 8 key

### ONE

One key

### OPEN_BRACKET

Open Bracket key

### P

P key

### PAGE_DOWN

Page down key

### PAGE_UP

Page up key

### PAUSE_BREAK

Pause/Break key

### PERIOD

Period key

### Peripheral

Peripheral Device

### PRINT_SCREEN

Print Screen key

### Q

Q key

### R

R key

### RIGHT_ALT

Right Alt key

### RIGHT_CONTROL

Right Control key

### RIGHT_SHIFT

Right Shift key

### RIGHT_WINDOWS

Right Windows key

### S

S key

### SCROLL_LOCK

Scroll Lock key

### SEMICOLON

Semicolon key

### SEVEN

Seven key

### SIX

Six key

### SPACE

Spacebar key

### T

T key

### TAB

Tab key

### THREE

Three key

### TILDE

Tilde key

### TWO

Two key

### U

U key

### V

V key

### VOLUME_DOWN

Volume Down

### VOLUME_MUTE

Volume Mute

### VOLUME_UP

Volume Up

### W

W key

### X

X key

### Y

Y key

### Z

Z key

### ZERO

Zero key


## ColorSpectrum

A class that represents a spectrum of colors. After creating an instance, you can then retrieve a blended color within a range of [0.0f, 1.0f].

### Constructor

Creates a default ColorSpectrum instance with red color on either end.

### Constructor(otherspectrum)

Copy constructor, Creates a new ColorSpectrum instance with data from the passed ColorSpectrum.

| Name | Description |
| ---- | ----------- |
| otherspectrum | *Aurora.EffectsEngine.ColorSpectrum*<br>The passed ColorSpectrum |

### Constructor(color)

Creates a ColorSpectrum instance with a specified color on either end.

| Name | Description |
| ---- | ----------- |
| color | *System.Drawing.Color*<br> |

### Constructor(startcolor, endcolor)

Creates a ColorSpectrum instance with a start color on one end, and end color on the other end.

| Name | Description |
| ---- | ----------- |
| startcolor | *System.Drawing.Color*<br>The starting color (at 0.0f) |
| endcolor | *System.Drawing.Color*<br>The ending color (at 1.0f) |

### Constructor(colorslist)

Creates a ColorSpectrum instance with equidistant colors from the passed array of colors.

| Name | Description |
| ---- | ----------- |
| colorslist | *System.Drawing.Color[]*<br>The passed array of colors |

### CorrectPosition(position)

Returns the corrected position on the color spectrum

| Name | Description |
| ---- | ----------- |
| position | *System.Single*<br>The position value to be corrected |

#### Returns

The corrected position value of range [0.0f, 1.0f]

### Flip

Reverses the colors and their positions of the ColorSpectrum.

### GetColorAt(position, max_position)

Retrieves the color from the ColorSpectrum at a specified position.

| Name | Description |
| ---- | ----------- |
| position | *System.Single*<br>The position value of range |
| max_position | *System.Single*<br>The maxiumum position value, used to calculate a value in [0.0f , 1.0f] range |

#### Returns

The color

### Rainbow

A predefined rainbow ColorSpectrum

### RainbowLoop

A predefined seamless rainbow ColorSpectrum

### SetColorAt(position, color)

Adds a new color or sets an existing color at a specified position.

| Name | Description |
| ---- | ----------- |
| position | *System.Single*<br>The position value of range [0.0f, 1.0f] |
| color | *System.Drawing.Color*<br>The color to be set |

### Shift(shift_amount)

Shifts the internal position counter by a specified amount.

| Name | Description |
| ---- | ----------- |
| shift_amount | *System.Single*<br>The amount to shift the internal counter by |

### ToLinearGradient(width, height, x, y)

Converts the instance of ColorSpectrum into a LinearGradientBrush

| Name | Description |
| ---- | ----------- |
| width | *System.Single*<br>The width of the LinearGradientBrush |
| height | *System.Single*<br>The height of the LinearGradientBrush |
| x | *System.Single*<br>The X coordinate of the LinearGradientBrush |
| y | *System.Single*<br>The Y coordinate of the LinearGradientBrush |

#### Returns

The resulting LinearGradientBrush


## EffectFrame

A class representative of one frame. Contains a list of EffectLayers as layers and overlay layers.

### Constructor

A default constructor for EffectFrame class

### AddLayers(effectLayers)

Adds layers into the frame

| Name | Description |
| ---- | ----------- |
| effectLayers | *Aurora.EffectsEngine.EffectLayer[]*<br>Array of layers to be added |

### AddOverlayLayers(effectLayers)

Add overlay layers into the frame

| Name | Description |
| ---- | ----------- |
| effectLayers | *Aurora.EffectsEngine.EffectLayer[]*<br>Array of layers to be added |

### GetLayers

Gets the queue of layers

#### Returns

Queue of layers

### GetOverlayLayers

Gets the queue of overlay layers

#### Returns

Queue of overlay layers


## EffectLayer

A class representing a bitmap layer for effects

### Constructor

Creates a new instance of the EffectLayer class with default parameters.

### Constructor(another_layer)

A copy constructor, Creates a new instance of the EffectLayer class from another EffectLayer instance.

| Name | Description |
| ---- | ----------- |
| another_layer | *Aurora.EffectsEngine.EffectLayer*<br>EffectLayer instance to copy data from |

### Constructor(name)

Creates a new instance of the EffectLayer class with a specified layer name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>A layer name |

### Constructor(name, effect, effect_config, rect)

Creates a new instance of the EffectLayer class with a specified layer name. And applies a LayerEffect onto this EffectLayer instance. Using the parameters from LayerEffectConfig and a specified region in RectangleF

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>A layer name |
| effect | *Aurora.Settings.LayerEffects*<br>An enum specifying which LayerEffect to apply |
| effect_config | *Aurora.Settings.LayerEffectConfig*<br>Configurations for the LayerEffect |
| rect | *System.Drawing.RectangleF*<br>A rectangle specifying what region to apply effects in |

### Constructor(name, color)

Creates a new instance of the EffectLayer class with a specified layer name. And fills the layer bitmap with a specified color.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>A layer name |
| color | *System.Drawing.Color*<br>A color to fill the bitmap with |

### AddPostFunction(function)

Adds a post function to the EffectLayer, to be executed at render time.

| Name | Description |
| ---- | ----------- |
| function | *Aurora.EffectsEngine.EffectColorFunction*<br> |

### CreateRainbowBrush

Creates a rainbow gradient brush, to be used in effects.

#### Returns

Rainbow LinearGradientBrush

### DrawColorZones(colorzones)

Draws ColorZones on the layer bitmap.

| Name | Description |
| ---- | ----------- |
| colorzones | *Aurora.Settings.ColorZone[]*<br>An array of ColorZones |

### DrawFreeForm(freeform, color)

Draws a FreeFormObject on the layer bitmap using a specified color.

| Name | Description |
| ---- | ----------- |
| freeform | *Aurora.Settings.FreeFormObject*<br>The FreeFormObject that will be filled with a color |
| color | *System.Drawing.Color*<br>The color to be used |

### Fill(brush)

Fills the entire bitmap of the EffectLayer with a specified brush.

| Name | Description |
| ---- | ----------- |
| brush | *System.Drawing.Brush*<br>Brush to be used during bitmap fill |

### Fill(color)

Fills the entire bitmap of the EffectLayer with a specified color.

| Name | Description |
| ---- | ----------- |
| color | *System.Drawing.Color*<br>Color to be used during bitmap fill |

### Get(key)

Retrieves a color of the specified DeviceKeys key from the bitmap

| Name | Description |
| ---- | ----------- |
| key | *Aurora.Devices.DeviceKeys*<br>Key |

#### Returns

Color of the Key

### Get(x, y)

Retrieves a color of the specified X and Y coordinate on the bitmap

| Name | Description |
| ---- | ----------- |
| x | *System.Int32*<br>X Coordiante on the bitmap |
| y | *System.Int32*<br>Y Coordinate on the bitmap |

#### Returns

Color at (X,Y)

### GetBitmap

Get the current layer bitmap.

#### Returns

Layer Bitmap

### GetGraphics

Get an instance of Drawing.Graphics, to allow drawing on the bitmap.

#### Returns

Graphics instance

### op_Addition(lhs, rhs)

+ Operator, sums two EffectLayer together.

| Name | Description |
| ---- | ----------- |
| lhs | *Aurora.EffectsEngine.EffectLayer*<br>Left Hand Side EffectLayer |
| rhs | *Aurora.EffectsEngine.EffectLayer*<br>Right Hand Side EffectLayer |

#### Returns

A new instance of EffectLayer, which is a combination of two passed EffectLayers

### op_Multiply(layer, value)

* Operator, Multiplies an EffectLayer by a double, adjusting opacity and color of the layer bitmap.

| Name | Description |
| ---- | ----------- |
| layer | *Aurora.EffectsEngine.EffectLayer*<br>EffectLayer to be adjusted |
| value | *System.Double*<br>Double value that each bit in the bitmap will be multiplied by |

#### Returns

The passed instance of EffectLayer with adjustments

### PercentEffect(spectrum, keys, value, total, percentEffectType)

Draws a percent effect on the layer bitmap using DeviceKeys keys and a ColorSpectrum.

| Name | Description |
| ---- | ----------- |
| spectrum | *Aurora.EffectsEngine.ColorSpectrum*<br>The ColorSpectrum to be used as a "Progress bar" |
| keys | *Aurora.Devices.DeviceKeys[]*<br>The array of keys that the percent effect will be drawn on |
| value | *System.Double*<br>The current progress value |
| total | *System.Double*<br>The maxiumum progress value |
| percentEffectType | *Aurora.Settings.PercentEffectType*<br>The percent effect type |

### PercentEffect(spectrum, freeform, value, total, percentEffectType)

Draws a percent effect on the layer bitmap using a FreeFormObject and a ColorSpectrum.

| Name | Description |
| ---- | ----------- |
| spectrum | *Aurora.EffectsEngine.ColorSpectrum*<br>The ColorSpectrum to be used as a "Progress bar" |
| freeform | *Aurora.Settings.FreeFormObject*<br>The FreeFormObject that the progress effect will be drawn on |
| value | *System.Double*<br>The current progress value |
| total | *System.Double*<br>The maxiumum progress value |
| percentEffectType | *Aurora.Settings.PercentEffectType*<br>The percent effect type |

### PercentEffect(spectrum, sequence, value, total, percentEffectType)

Draws a percent effect on the layer bitmap using a KeySequence and a ColorSpectrum.

| Name | Description |
| ---- | ----------- |
| spectrum | *Aurora.EffectsEngine.ColorSpectrum*<br>The ColorSpectrum to be used as a "Progress bar" |
| sequence | *Aurora.Settings.KeySequence*<br>The sequence of keys that the percent effect will be drawn on |
| value | *System.Double*<br>The current progress value |
| total | *System.Double*<br>The maxiumum progress value |
| percentEffectType | *Aurora.Settings.PercentEffectType*<br>The percent effect type |

### PercentEffect(foregroundColor, backgroundColor, keys, value, total, percentEffectType)

Draws a percent effect on the layer bitmap using an array of DeviceKeys keys and solid colors.

| Name | Description |
| ---- | ----------- |
| foregroundColor | *System.Drawing.Color*<br>The foreground color, used as a "Progress bar color" |
| backgroundColor | *System.Drawing.Color*<br>The background color |
| keys | *Aurora.Devices.DeviceKeys[]*<br>The array of keys that the percent effect will be drawn on |
| value | *System.Double*<br>The current progress value |
| total | *System.Double*<br>The maxiumum progress value |
| percentEffectType | *Aurora.Settings.PercentEffectType*<br>The percent effect type |

### PercentEffect(foregroundColor, backgroundColor, freeform, value, total, percentEffectType)

Draws a percent effect on the layer bitmap using a FreeFormObject and solid colors.

| Name | Description |
| ---- | ----------- |
| foregroundColor | *System.Drawing.Color*<br>The foreground color, used as a "Progress bar color" |
| backgroundColor | *System.Drawing.Color*<br>The background color |
| freeform | *Aurora.Settings.FreeFormObject*<br>The FreeFormObject that the progress effect will be drawn on |
| value | *System.Double*<br>The current progress value |
| total | *System.Double*<br>The maxiumum progress value |
| percentEffectType | *Aurora.Settings.PercentEffectType*<br>The percent effect type |

### PercentEffect(foregroundColor, backgroundColor, sequence, value, total, percentEffectType)

Draws a percent effect on the layer bitmap using a KeySequence with solid colors.

| Name | Description |
| ---- | ----------- |
| foregroundColor | *System.Drawing.Color*<br>The foreground color, used as a "Progress bar color" |
| backgroundColor | *System.Drawing.Color*<br>The background color |
| sequence | *Aurora.Settings.KeySequence*<br>The sequence of keys that the percent effect will be drawn on |
| value | *System.Double*<br>The current progress value |
| total | *System.Double*<br>The maxiumum progress value |
| percentEffectType | *Aurora.Settings.PercentEffectType*<br>The percent effect type |

### RenderLayer

Renders the post functions onto the layer bitmap.

### Set(key, color)

Sets a specific Devices.DeviceKeys on the bitmap with a specified color.

| Name | Description |
| ---- | ----------- |
| key | *Aurora.Devices.DeviceKeys*<br>DeviceKey to be set |
| color | *System.Drawing.Color*<br>Color to be used |

### Set(sequence, color)

Sets a specific KeySequence on the bitmap with a specified color.

| Name | Description |
| ---- | ----------- |
| sequence | *Aurora.Settings.KeySequence*<br>KeySequence to specify what regions of the bitmap need to be changed |
| color | *System.Drawing.Color*<br>Color to be used |

### Set(x, y, color)

Sets a specific coordinate on the bitmap with a specified color.

| Name | Description |
| ---- | ----------- |
| x | *System.Int32*<br>X Coordinate on the bitmap |
| y | *System.Int32*<br>Y Coordinate on the bitmap |
| color | *System.Drawing.Color*<br>Color to be used |

### SetOneKey(key, color)

Sets one DeviceKeys key with a specific color on the bitmap

| Name | Description |
| ---- | ----------- |
| key | *Aurora.Devices.DeviceKeys*<br>DeviceKey to be set |
| color | *System.Drawing.Color*<br>Color to be used |

### ToString

Returns the layer name

#### Returns

Layer name


## LightEvent

Class responsible for applying EffectLayers to an EffectFrame based on GameState information.

### IsEnabled

Returns whether or not this LightEvent is active

#### Returns

A boolean value representing if this LightEvent is active

### UpdateLights(frame)

Adds new layers to the passed EffectFrame instance based on GameState information.

| Name | Description |
| ---- | ----------- |
| frame | *Aurora.EffectsEngine.EffectFrame*<br>EffectFrame instance to which layers will be added |

### UpdateLights(frame, new_game_state)

Adds new layers to the passed EffectFrame instance based on GameState information as well as process a new GameState instance.

| Name | Description |
| ---- | ----------- |
| frame | *Aurora.EffectsEngine.EffectFrame*<br>EffectFrame instance to which layers will be added |
| new_game_state | *Aurora.Profiles.GameState*<br>GameState instance which will be processed before adding new layers |


## FreeFormObject

A class representing a region within a bitmap.

### Constructor

Creates a default instance of the FreeFormObject

### Constructor(x, y, width, height, angle)

Creates an instance of the FreeFormObject with specified parameters.

| Name | Description |
| ---- | ----------- |
| x | *System.Single*<br>The X coordinate |
| y | *System.Single*<br>The Y coordinate |
| width | *System.Single*<br>The Width |
| height | *System.Single*<br>The Height |
| angle | *System.Single*<br>The rotation angle |

### Angle

Get/Set the rotation angle of this region.

### Equals(p)

An equals function, compares this instance of FreeFormObject to another instance of FreeFormObject and returns whether or not they are equal.

| Name | Description |
| ---- | ----------- |
| p | *Aurora.Settings.FreeFormObject*<br>An instance of FreeFormObject to be compared |

#### Returns

A boolean value representing equality

### Equals(obj)

An equals function, compares this instance of FreeFormObject to another object and returns whether or not they are equal.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br>An object to be compared |

#### Returns

A boolean value representing equality

### GetHashCode

Generates a hash code representing this FreeFormObject

#### Returns

A hashcode unique to this FreeFormObject

### Height

Get/Set the Height of this region.

### Type

Get/Set the type of this region.

### ValuesChanged

Event for when any value of this FreeFormObject changes.

### Width

Get/Set the Width of this region.

### X

Get/Set the X coordinate for this region.

### Y

Get/Set the Y coordinate for this region.


## FreeFormType

The type of the FreeForm region.


## KeySequence

A class representing a series of DeviceKeys keys or a freeform region

### freeform

The Freeform object to be used with KeySequenceType.FreeForm type

### keys

An array of DeviceKeys keys to be used with KeySequenceType.Sequence type.

### type

The type of this KeySequence instance.


## KeySequenceType

The type of the KeySequence

### FreeForm

Sequence uses a freeform region

### Sequence

Sequence uses an array of DeviceKeys keys


## ValuesChangedEventHandler

A delegate for a changed value

| Name | Description |
| ---- | ----------- |
| newobject | *Unknown type*<br>The current instance of FreeFormObject |


## ColorUtils

Various color utilities

### AddColors(background, foreground)

Adds two colors together by using the alpha component of the foreground color

| Name | Description |
| ---- | ----------- |
| background | *System.Drawing.Color*<br>The background color |
| foreground | *System.Drawing.Color*<br>The foreground color (must have transparency to allow color blending) |

#### Returns

The sum of two colors

### BlendColors(background, foreground, percent)

Blends two colors together by a specified amount

| Name | Description |
| ---- | ----------- |
| background | *System.Drawing.Color*<br>The background color (When percent is at 0.0D, only this color is shown) |
| foreground | *System.Drawing.Color*<br>The foreground color (When percent is at 1.0D, only this color is shown) |
| percent | *System.Double*<br>The blending percent value |

#### Returns

The blended color

### ColorByteMultiplication(color, value)

Multiplies a byte by a specified double balue

| Name | Description |
| ---- | ----------- |
| color | *System.Byte*<br>Part of the color, as a byte |
| value | *System.Double*<br>The value to multiply the byte by |

#### Returns

The color byte

### DrawingColorToMediaColor(in_color)

Converts from System.Drawing.Color to System.Windows.Media.Color

| Name | Description |
| ---- | ----------- |
| in_color | *System.Drawing.Color*<br>A Drawing Color |

#### Returns

A Windows Media Color

### GenerateRandomColor

Generates a random color

#### Returns

A random color

### GenerateRandomColor(baseColor)

Generates a random color within a certain base color range

| Name | Description |
| ---- | ----------- |
| baseColor | *System.Drawing.Color*<br>A base color range |

#### Returns

A random color within a base range

### MediaColorToDrawingColor(in_color)

Converts from System.Windows.Media.Color to System.Drawing.Color

| Name | Description |
| ---- | ----------- |
| in_color | *System.Windows.Media.Color*<br>A Windows Media Color |

#### Returns

A Drawing Color

### MultiplyColorByScalar(color, scalar)

Multiplies a Drawing Color instance by a scalar value

| Name | Description |
| ---- | ----------- |
| color | *System.Drawing.Color*<br>The color to be multiplied |
| scalar | *System.Double*<br>The scalar amount for multiplication |

#### Returns

The multiplied Color
