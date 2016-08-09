# Time.IsCurrentTimeBetween Method (Int32, Int32, Int32, Int32)
 

Determines whether the two specified hour and minute marks are inbetween the current time

**Namespace:**&nbsp;<a href="N_Aurora_Utils">Aurora.Utils</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public static bool IsCurrentTimeBetween(
	int start_hour,
	int start_minute,
	int end_hour,
	int end_minute
)
```


#### Parameters
&nbsp;<dl><dt>start_hour</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting hour</dd><dt>start_minute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting minute</dd><dt>end_hour</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The ending hour</dd><dt>end_minute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The ending minute</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A boolean representing if the current time falls between the two hours and minutes

## See Also


#### Reference
<a href="T_Aurora_Utils_Time">Time Class</a><br /><a href="Overload_Aurora_Utils_Time_IsCurrentTimeBetween">IsCurrentTimeBetween Overload</a><br /><a href="N_Aurora_Utils">Aurora.Utils Namespace</a><br />