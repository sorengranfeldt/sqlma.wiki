# Logging and troubleshooting
The MA uses extensive tracing throughout the code. You can get at this information in different manners. So, when configuring and creating/testing script, you can use a tool like [DebugView](http://technet.microsoft.com/en-us/sysinternals/bb896647) to catch tracing information from this MA.

Make sure 'Capture Global Win32' is ticked in the Capture menu of and for a more readable tracelog in DebugView, you should remove the tickmark at "Force Carriage Returns" under Options in DebugView.

Other errors and warnings that are not caught by the MA and the logging mechanics can be found in the Application Event Log on your Synchronization Server.

Also, you can add the listener below to the _miiserver.exe.config.xml_ in the _Bin_ subdirectory of the Synchronization Service installation directory (typically C:\Program Files\Microsoft Forefront Identity Manager\2010\Synchronization Service\Bin)

{code:xml}
<source name="SQL.MA" switchValue="Verbose">
  <listeners>
    <remove name='Default' />
    <add name="SQL.MA" type="System.Diagnostics.TextWriterTraceListener"  initializeData="c:\temp\SQL.MA.log" />
  </listeners>
</source>
{code:xml}

