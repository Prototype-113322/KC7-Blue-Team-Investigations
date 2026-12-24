Wipe away your tears. It's time to figure out how the threat actor compromised the domain controller.

---

**Q: 1. What username was used to log into the DOMAIN_CONTROLLER_SERVER?**

```kql
AuthenticationEvents
| where src_ip contains "10.10.0.138"
| where hostname contains "DOMAIN_CONTROLLER_SERVER"
```

**Answer:** lihenry_domain_admin

```json
{
"timestamp": "2024-02-02 03:32:53+00:00",
"hostname": "DOMAIN_CONTROLLER_SERVER",
"src_ip": "10.10.0.138",
"user_agent": "Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 10.0; WOW64; Trident/4.0)",
"username": "lihenry_domain_admin",
"result": "Successful Login",
"password_hash": "ce92b8ed5ca434102224a442119d3663",
"description": "A user attempted to log into the host machine via Remote Destop Protocol (RDP). The logon was successful."
}
```

It looks like the threat actor stole domain admin credentials, and used them to log into the domain controller! 😱

The threat actor must have stolen these credentials from somewhere else in the network.

---

**Q: 2. What laptop did the lihenry_domain_admin account sign into? (Enter the hostname)**

```kql
AuthenticationEvents
| where username contains "lihenry_domain_admin" // GJ95-LAPTOP
```

Let's see if we can find evidence of the threat actor stealing the domain admin credentials from GJ95-LAPTOP.

Mimikatz is a popular credential dumping tool used by malicious actors.

---

**Q: 3. What is the MITRE ATT&CK ID for mimikatz?**

**Answer:** S0002

Let's check to see if the threat actor ran mimikatz on GJ95-LAPTOP.

4. Did the threat actor run mimikatz on this device? If so, enter the command line the attacker ran. If not, enter no.

**Answer:** totally_not_mimikatz.exe "sekurlsa::logonpasswords"

```json
{
"timestamp": "2024-02-02 08:03:29+00:00",
"parent_process_name": "cmd.exe",
"parent_process_hash": "614ca7b627533e22aa3e5c3594605dc6fe6f000b0cc2b845ece47ca60673ec7f",
"process_commandline": "totally_not_mimikatz.exe \"sekurlsa::logonpasswords\"",
"process_name": "totally_not_mimikatz.exe",
"process_hash": "1be067916bd093da05afccd36104dc3caac27de8d6d6e3006ff30264ffef0d3e",
"hostname": "GJ95-LAPTOP",
"username": "vaorozco"
}
```

That's not great. The attackers dumped credentials on this device.

5. Who does this device belong to? (Enter the employee's name)

```kql
Employees
| where hostname contains "GJ95-LAPTOP"
| distinct name // Valerie Orozco
```

---

**Q: 6. Was Valerie Orozco targeted in the phishing emails sent from Barry Shmelly?**

**Answer:** Yes

![alt text](image.png)

---

**Q: 7. What is the name of the file that was sent to Valerie in the phishing email?**

```kql
Email
| where sender contains "barry_shmelly"
| where recipient contains "valerie"
```

**Answer:** Employee_Contact_List_Updated_March_2024.docx.exe

```json
{
"timestamp": "2024-02-01 02:40:30+00:00",
"sender": "barry_shmelly@encryptoderafinancial.com",
"reply_to": "barry_shmelly@encryptoderafinancial.com",
"recipient": "valerie_orozco@encryptoderafinancial.com",
"subject": "Urgent: Network Security Vulnerability Detected",
"verdict": "CLEAN",
"link": "http://update-finance-security.biz/public/images/files/Employee_Contact_List_Updated_March_2024.docx.exe"
}
```

8. Did Valerie click the link? If so, enter the timestamp when she clicked the link. If not, enter 'no'

```kql
FileCreationEvents
| where filename contains "Employees_Contact_List" // No
```

Hmm.. so the threat actor didn't successfully phish Valerie. But we know the actor dumped credentials on her machine.

Now we have to find out how the actor got onto Valerie's machine.

---

**Q: 9. How many different user accounts logged into Valerie's machine?**

```kql
AuthenticationEvents
| where hostname contains "GJ95-LAPTOP"
| distinct username // 3
```

vaorozco
systadmi_local_admin
lihenry_domain_admin

Of the three accounts that logged into Valerie's account, we've already seen two: vaorozco (Valerie's account) and (lihenry_domain_admin), the account the threat actor stole from Valerie's machine.

The third account, systadmi_local_admin, is new! Let's look closer at that one.

---

**Q: 10. How many unique hosts did this user account attempt to log into?**

```kql
AuthenticationEvents
| where username contains "systadmi_local_admin"
| distinct hostname
```

IWWS-LAPTOP
MEED-DESKTOP
QW91-MACHINE
Z9UO-DESKTOP
GJ95-LAPTOP
AG72-DESKTOP
I6H9-DESKTOP

It looks like the account systadmi_local_admin was compromised. Let's find out how those credentials were stolen!

Run the query below… It's a little more complicated than you're used to. That's okay! Sometimes analysts don't write queries themselves, but they instead use queries someone else wrote for them!

The systadmi_local_admin account should only be used to log in to devices that belong to IT-related users.

---

**Q: 11. Which user NOT in an IT role was improperly using the systadmi_local_admin credentials? (This is likely a sign of compromise)**

```kql
let hosts = FileCreationEvents
| where filename has "screenconnect"
| distinct hostname;
AuthenticationEvents
| where hostname in (hosts)
| where username has "systadmi"
| where result has "Successful"
| join (
Employees
| project ip_addr,role,email_addr,name
) on $left.src_ip==$right.ip_addr
| project SourceIpName=name, a="who is a", SourceIpUserRole=role, b="logged onto",hostname, c="using", username, d="at",timestamp
```

**Answer:** Robin Kirby (Risk Analyst)

SourceIpName a SourceIpUserRole b hostname c username d timestamp
Lynda Smith who is a System Administrator logged onto 3RMK-DESKTOP using systadmi_local_admin at 2024-02-02 01:51:52+00:00
Mandy Roemer who is a IT Helpdesk Technician logged onto QW91-MACHINE using systadmi_local_admin at 2023-12-20 13:27:35+00:00
Robin Kirby who is a Risk Analyst logged onto QW91-MACHINE using systadmi_local_admin at 2024-02-01 07:46:28+00:00
Evia Mills who is a IT Helpdesk Technician logged onto 3RMK-DESKTOP using systadmi_local_admin at 2023-12-24 07:51:51+00:00
Gerald Oliver who is a IT Helpdesk Technician logged onto 3RMK-DESKTOP using systadmi_local_admin at 2024-01-04 13:11:13+00:00
Randall Richards who is a IT Security Specialist logged onto 3RMK-DESKTOP using systadmi_local_admin at 2023-12-28 10:14:03+00:00
Joseph Lopez who is a IT Helpdesk Technician logged onto 3RMK-DESKTOP using systadmi_local_admin at 2023-12-16 14:05:30+00:00
Michelle Lantz who is a IT Helpdesk Technician logged onto 3RMK-DESKTOP using systadmi_local_admin at 2024-01-18 10:48:38+00:00

---

**Q: 12. When was Robin phished by Barry Shmelly's account?**

```kql
let robinKirbyEmail = Employees
| where name contains "Robin Kirby"
| distinct email_addr;
Email
| where sender contains "barry_shmelly"
| where recipient in (robinKirbyEmail)
```

```json
{
"timestamp": "2024-02-01 03:59:30+00:00",
"sender": "barry_shmelly@encryptoderafinancial.com",
"reply_to": "barry_shmelly@encryptoderafinancial.com",
"recipient": "robin_kirby@encryptoderafinancial.com",
"subject": "Critical: Network Security Vulnerability Detected",
"verdict": "CLEAN",
"link": "http://update-finance-security.biz/public/public/Company_Financials_Q1_2024_Review.xlsx.exe"
}
```

So Robin WAS phished by Barry Shmelly's account!

Let's recap. A threat actor 😈 compromised Barry Shmelly's account and logged into it from 143.38.175.105. Once the actor gained access to Barry's account, they used it to target 9 employees in a phishing 🎣 attack.

One of the users compromised by this phish was Robin Kirby. The threat actor used stolen local admin credentials 🔑 to move laterally and login from Robin Kirby's machine to Valerie Orozco's machine!

Once they accessed Valerie's machine, they dumped the domain admin credentials, then logged in to the domain controller 👑. They used their access to the domain controller to deploy ransomware to 306 machines at Encryptodera.

Congrats! You solved the mystery of the ransomware attack! 👏
