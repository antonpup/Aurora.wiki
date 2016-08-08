# Devices documentation

<table>
<tbody>
<tr>
<td><a href="#device">Device</a></td>
<td><a href="#devicekeys">DeviceKeys</a></td>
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

A boolean value representing the success of this call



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
