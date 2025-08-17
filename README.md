# Stackfull Software Runbook

_Windows domain onboarding runbook for new hires at Stackfull Software._

## Purpose
This runbook is for setting up a machine for new hires on the **contoso.com** Domain.

---

## Step 1: Join the Computer to the Domain

**Client Computer:** Desktop-2  
**Domain:** contoso.com  

1. Configure DNS to point to the domain controller:
   - Log in to the client computer (e.g., Desktop-2).  
   - Go to: `Control Panel > Network and Internet > Network and Sharing Center > Change adapter settings`.  
   - Right-click your active network → **Properties**.  
   - Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.  
   - Set the **Preferred DNS server** to the domain controller’s IP (e.g., `172.31.45.95`).  
   - Click **OK** and close all dialogs.

2. Join the domain:
   - Open **System Properties** (`File Explorer > Right-click This PC > Properties > Advanced System Settings`).  
   - Go to the **Computer Name** tab → Click **Change…**  
   - Select **Domain**, enter: `contoso.com`, then click **OK**.  
   - Enter credentials:  
     ```
     Username: administrator
     Password: Pa$$w0rd
     ```
   - After a successful join, click **OK**, then restart the computer.

---

## Step 2: Create the User Account on the Server

1. Switch to the server.  
2. Open **Server Manager > Tools > Active Directory Users and Computers**.  
3. Navigate to **Users**.  
4. Click **Action > New > User**.  
5. Fill in the new user details and set the password.  
   - Check: **User must change password at next logon**.

---

## Step 3: Create Department Group and Place the User In It

1. In **Active Directory Users and Computers**, click **Action > New > Group**.  
2. Enter the department group name and press **OK**.  
3. To add a user to the group:  
   - Right-click the user → **Add to a group…**  
   - Enter the group name → Click **Check Names** → **OK**.

---

## Step 4: Create Department Share

1. On the server, create a folder named after the department group.  
2. Right-click folder → **Properties > Sharing > Advanced Sharing**.  
3. Check **Share this folder** and name it after the department group.  
4. Click **Permissions**:  
   - Add the department group and give **Read/Write (Change)** permissions.  
5. Test:
   - Inside the folder, create a text file with `Hello!`.  
   - On the client computer, verify that the file is accessible.

---

## Step 5: Create an OU (Organizational Unit) and Move Objects Into It

1. In **Active Directory Users and Computers**, right-click `contoso.com` → **Action > New > OU**.  
2. Name the OU after your department.  
3. Move objects (computers, users, groups) into the OU:  
   - Right-click the object → **Move…** → Select the OU.  
4. To add a GPO:  
   - Open **Server Manager > Tools > Group Policy Management**.  
   - Right-click your OU → **Create a GPO in this domain and link it here**.

---

## Step 6: Add Rules to the GPO

Open **Group Policy Management**, right-click your GPO → **Edit**.  

### Rule 1: Show Message on Startup
- Path: `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options`.  
- Edit **Interactive logon: Message text for users attempting to log on**.  
- Enter:  
  ```
  Do not install unauthorized programs.
  ```

### Rule 2: Prevent Access to CMD
- Path: `User Configuration > Policies > Administrative Templates > System`.  
- Edit **Prevent access to the command prompt** → Enable.

### Rule 3: Map Department Share on User Login
- Path: `User Configuration > Preferences > Windows Settings > Drive Maps`.  
- Right-click → **New > Mapped Drive**.  
- Configure:  
  - Action: `Create`  
  - Location: `\ServerName\HR` (or use server IP)  
  - Drive Letter: Choose unused letter  
  - Reconnect: Checked  
  - Label: Descriptive name

---

## Step 7: Check for Last Successful Login

1. On the server, open **Event Viewer**.  
2. Go to **Windows Logs > Security**.  
3. Click **Filter Current Log** → Enter Event ID: `4624`.  
4. Review the latest logon entry.

---

## Step 8: Check the Latest Installed Program

Open **PowerShell** and run:
```powershell
Get-WmiObject -Class Win32_Product | Sort-Object InstallDate -Descending | Select-Object Name, InstallDate -First 1
```

This shows the latest installed program and its install date.

---

## Step 9: Get a List of Running Services

1. Open **Notepad** and enter:  
   ```powershell
   Get-Service | Where-Object {$_.Status -eq "Running"} > "running_services.txt"
   ```
2. Save as a `.ps1` file in the Documents folder.  
3. Run in PowerShell:  
   ```powershell
   .\ScriptName.ps1
   ls
   ```  
   - You should see `running_services.txt`.  
4. Open the file to confirm it lists all running services.

---

## Step 10: Completion

🎉 The new hire machine is now fully set up and ready for use!
