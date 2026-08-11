### Command 1
ssh -T git@github.com

### Result
git@github.com: Permission denied (publickey).

//This means there is a problem in authentication key, so we will check the existing keys on our device by using command 2

### Command 2
ls ~/.ssh

Result
    Directory: C:\Users\DELL\.ssh


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         8/11/2026  11:51 AM             92 known_hosts

//Once there is no keys on, so it means the key location is changed and we need to create a new one

### Command 3.1
//Create a key <br>
ssh-keygen -t ed25519 -C "your_email@example.com" <br>
اضغط Enter على "Enter file in which to save the key" (يحفظه في المكان الافتراضي) <br>
اضغط Enter مرتين تانيين لو مش عايز passphrase (أو حط واحدة لو حابب أمان زيادة)<br>
// Multiline in powershell ` and ctrl+z to undo

### command 3.2
//Run Agent and add a key <br>
//In bash we used eval command to run agent <br>
eval $(ssh-agent -s)
<br>//Activate <br>
ssh-add ~/.ssh/id_ed25519
<br> //In powershell extra command which is activate ssh agent <br>
Get-Service ssh-agent | Set-Service -StartupType Manual
<br>
Start-Service ssh-agent
<br>
//test its running <br>
Get-Service ssh-agent
<br>
//Activate <br>
ssh-add ~/.ssh/id_ed25519
<br> //OR use the complete path command for run and activate <br>
ssh-add "$env:USERPROFILE\.ssh\id_ed25519"

### Command 3.3
//show the key to copy it<br>
cat ~/.ssh/id_ed25519.pub

### Command 3.4
//Add it to github -> settings -> Keys -> ssh secret

### Command 3.5
//Test the connection <br>
ssh -T git@github.com