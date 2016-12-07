# How to add mailbox full access to a group


Exchange web GUI does not permit to enable security groups to (shared) mailbox, and set “Send As” permission.
Only users having their own mailbox, are available from the web Exchange Control Panel:
![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup001.png)
  

I’m sharing this howto for add mailbox full access to a group, hoping may be useful for you :+1:  

1. Open “Active Directory Users and Computer” at your OU “Generic Mailbox” (create if it not exists)
![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup002.png)
<br>... and define a dedicated “Security Group”

2. Populate the group with the users who will have access to the mailbox
![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup003.png)

3. Download the Windows Power Shell script from [MailboxAddFullAccessRights.ps1](https://github.com/andreoidb64/MSExchange/raw/master/MailboxAddFullAccessRights.ps1)
<br>to your local computer and edit it (right click, Edit)
<br>![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup004.png)
<br>Set your properly environment to $ConnectionUri = “….”
<br>![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup005.png)
<br>then save and close the editor.

4. Right click, then “Run with PowerShell”
<br>![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup006.png)

5)	Enter your administrative credentials to the dialog box
<br>![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup007.png)

6)	Enter the mailbox User Logon Name and click OK button
<br>![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup008.png)

7)	Enter the Group Name to be allowed and click OK button
<br>![](https://github.com/andreoidb64/img/blob/master/MailboxAddFullAccessToGroup009.png)

8)	Just see the console window for success/errors logs.

**That’s all!**