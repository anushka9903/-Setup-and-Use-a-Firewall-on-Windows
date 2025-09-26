# Task 4: Setup and Use a Firewall on Windows

## Objective
The objective of this task is to configure and test basic firewall rules on Windows using only the Command Prompt (CMD). The rules will allow or block specific network traffic, and the session will be logged for documentation.

## Tools
- Windows Firewall (built-in)  
- Command Prompt (CMD)  

## Procedure
First, the firewall status was checked to confirm whether it is enabled for Domain, Private, and Public profiles. The following command was used:  
"netsh advfirewall show allprofiles"

Next, logging was enabled to record allowed and dropped connections. The log file was set to be stored in the default location. The following commands were executed:  
"netsh advfirewall set allprofiles logging filename="%systemroot%\system32\LogFiles\Firewall\pfirewall.log""  
"netsh advfirewall set allprofiles logging droppedconnections enable"  
"netsh advfirewall set allprofiles logging allowedconnections enable"

After this, custom firewall rules were created. To block incoming traffic on TCP port 8080, the following command was executed:  
"netsh advfirewall firewall add rule name="Block_TCP_8080" dir=in action=block protocol=TCP localport=8080"

To allow incoming traffic on TCP port 80 (HTTP), the following command was executed:  
"netsh advfirewall firewall add rule name="Allow_TCP_80" dir=in action=allow protocol=TCP localport=80"

To allow a specific application through the firewall, the following command was executed (with the program path replaced by the actual executable path):  
"netsh advfirewall firewall add rule name="Allow_MyApp" dir=in action=allow program="C:\Path\To\YourApp.exe" enable=yes"

All configured rules were then verified using the following command:  
"netsh advfirewall firewall show rule name=all"

For testing, the Telnet client was used. If Telnet was not installed, it was enabled through Windows optional features. To test the blocked port 8080, the following command was used:  
"telnet 127.0.0.1 8080"  
This should fail because port 8080 is blocked.

To test the allowed port 80, the following command was used:  
"telnet 127.0.0.1 80"  
This should succeed if a service is running on port 80.

Finally, the session outputs were saved into a text file for documentation using redirection. The following command was used to capture the results:  
"<your commands> >> C:\Users\Anush\Document\Task4_Session.txt 2>&1"

The generated text file can then be opened in Microsoft Word and saved as a PDF for submission.

## Conclusion
The firewall was successfully configured using CMD. Logging was enabled, custom rules to block and allow specific ports were created and verified, testing was performed using Telnet, and the session was saved for documentation.
