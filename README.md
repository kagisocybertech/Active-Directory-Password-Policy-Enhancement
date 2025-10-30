# Active Directory Password Policy Enhancement

## Description
Strengthened the security posture of a Windows Server Active Directory domain by creating and applying a dedicated Group Policy Object (GPO) that enforces a robust password policy. The default domain policy was insufficient, so a new GPO named **Password Policy** was created and configured to mandate stronger passwords for all users in the `window.local` domain.

## Key skills demonstrated
- Active Directory management  
- Group Policy Object (GPO) creation & management  
- Windows Server security policy configuration  
- Technical documentation

## Prerequisites
1. Windows Server installed (VM or physical).  
2. Active Directory Domain Services (AD DS) installed and a domain created.  
3. Group Policy Management Console (GPMC) available on the management workstation or server.

## Walk-through (step-by-step)
1. **Open Group Policy Management**  
   - Launch the Group Policy Management console and navigate to your forest and domain (`window.local`).<br/>
<img src="https://imgur.com/MGzFN0Q.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

2. **Create a new GPO**  
   - Right-click the domain (`window.local`) → *Create a GPO in this domain, and Link it here...*  
   - Name the GPO: `Password Policy`.<br/>
<img src="https://imgur.com/0M7WJ4m.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

3. **Locate the new GPO**  
   - Confirm `Password Policy` appears under **Group Policy Objects** for the domain.<br/>
<img src="https://imgur.com/kNPhPGy.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />


4. **Edit the GPO**  
   - Right-click `Password Policy` → *Edit* to open the Group Policy Management Editor. <br/>
<img src="https://imgur.com/fI0fPIB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

5. **Navigate to password policy settings**  
   - Path: `Computer Configuration` → `Policies` → `Windows Settings` → `Security Settings` → `Account Policies` → `Password Policy`. <br/>
<img src="https://imgur.com/37C29Hl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

6. **Set minimum password length**  
   - Double-click **Minimum password length** → check **Define this policy setting** → set to **12** characters → *Apply* → *OK*. <br/>
<img src="https://imgur.com/te5aHKW.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

7. **Enable password complexity**  
   - Double-click **Password must meet complexity requirements** → set to **Enabled** → *Apply* → *OK*.  
   - This setting requires passwords to include upper-case, lower-case, numbers and symbols. <br/>
<img src="https://imgur.com/CIWx6lP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

8. **Verify settings**  
   - Review the Password Policy node to ensure changes were applied. Confirm final visible configuration. <br/>
<img src="https://imgur.com/SuG1WKl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

## Final policy (configured)
- **Minimum password length:** 12 characters  
- **Password complexity:** Enabled (mix of upper/lowercase letters, numbers, symbols)

## Outcome & summary
A dedicated `Password Policy` GPO enforces domain-wide stronger password requirements for `window.local`. These settings reduce the risk of unauthorized access caused by weak or easily guessable passwords. Once Group Policy is processed on clients and domain controllers, the policy will apply to all users and computers in the domain.
