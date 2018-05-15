### Requirements:
* You need Visual Studio
* Access to a server where you can schedule the scripts to run
* Scheduled task needs to be run with AD read-only permissions, should be able to run Query User command and logoff on remote servers
* You will need to create Windows share, or use an existing share with read-write permissions to the above-used account for scheduled tasks

# Front-end changes in vb.net
Following changes are required:
1. Username
2. Windows share path

**For the first change**: If you are using your existing username as the login account then you don't need to change anything otherwise here is where you make the change:
1. Open `Form1.vb` in path saved under `\vbNet\WindowsApp2`
2. Look for adminuser variable and change it to the required username
```
Dim adminuser As String
    Private Sub Form1_Load(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles MyBase.Load
        Dim timer As New Timer()
        Dim userid As String = Environment.UserName

        'I am using this to manipulate existing username
        'adminuser = userid.Substring(0, 2) & "adminuser" <--- you can also manipulate it for dynamically selecting a username

        adminuser = userid <---- make the change here

```
**For the second change:** Update the Windows share path. Search for this text `\\FQDN-ServerName\sessionlogs\` and replace it with appropriate Windows shared path. You will find few lines to replace.
Note: You will need to create windows share first if it's not already created.
**Example:**
```
    Private Sub timer_Tick(ByVal sender As Object, ByVal e As EventArgs)
        If TimerBox.Text = 0 Then
            RefreshButton.PerformClick()
            TimerBox.Text = 11
            'This is the location for locked out files, to show you if you account is locked out
            'change the server address 
            Dim stpath As String = "\\FQDN-ServerName\sessionlogs\" & adminuser & ".locked" <---- replace the path with your path
```
Once all above changes are done you can test and create this app (.exe). 
* For testing: Click **Debug** > **Start Debugging** to do a test.
* When you are ready to create the app just Click on **Build** > **Build Solution**

# Back-end changes in both PowerShell script and scheduled task
### PowerShell Changes:
This is all you need to change in both powershell scripts located under `\PowershellScripts`:
* Look for this line `$rootfolder = "D:\SessionLogs\" # make sure to change this path` in both scripts and change it to desired path (local drive or share path).

Above change is requried in `Find_Server_Disc_RDP_SessionsAutoLogOff.ps1` and `Find_Server_Disc_RDP_SessionsNoLogOff.ps1`.

### Scheduled Task change: 
For scheduled task you can simple import them but make sure to change the `run as account` and path where the `.ps1 script` is saved