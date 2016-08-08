# Logger.LogLine Method 
 

Logs a line into the currently used log file

**Namespace:**&nbsp;<a href="N_Aurora">Aurora</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public void LogLine(
	string message,
	Logging_Level level = Logging_Level.None,
	bool timestamp = true
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message you wish to log</dd><dt>level (Optional)</dt><dd>Type: <a href="T_Aurora_Logging_Level">Aurora.Logging_Level</a><br />The logging level of this message</dd><dt>timestamp (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A boolean value representing if a timestamp should be included</dd></dl>

## See Also


#### Reference
<a href="T_Aurora_Logger">Logger Class</a><br /><a href="N_Aurora">Aurora Namespace</a><br />