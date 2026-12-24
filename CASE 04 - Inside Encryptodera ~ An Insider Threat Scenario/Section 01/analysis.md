Now, we're getting started with the investigation!

A few employees have reported that Barry Shmelly has been behaving strangely. One employee showed you this tweet from Barry.

Normally Barry is a very cool, calm, and collected cat. But lately, here's been more of a snapping tiger. It might have something to do with the layoff rumors.

![alt text](image.png)

---

**Q: 1. What is Barry's role at the company?**

```kql
Employees
| where name contains "barry shmelly"
| distinct role // StackOverflow Copy Paster
```

You received an anymous tip from someone (who probably isn't a fan of Barry) that Barry has been slacking off at work. According to the tip, Barry sent the same "interesting" email to three other employees on January 16th.

Let's find those emails.

---

**Q: 2. What is Barry's email address?**

```kql
Employees
| where name contains "barry shmelly"
| distinct email_addr // barry_shmelly@encryptoderafinancial.com
```

3. What was the subject of the interesting email (the one on January 16th) that Barry sent

```kql
let barryEmail = Employees
| where name contains "barry shmelly"
| distinct email_addr;
Email
| where sender in (barryEmail)
| where timestamp >= (datetime("2024-01-16")) // I'm not coming in today. I'm sick of this place. We're all getting laid off anyway
```

```json
{
"timestamp": "2024-01-16 10:25:23+00:00",
"sender": "barry_shmelly@encryptoderafinancial.com",
"reply_to": "barry_shmelly@encryptoderafinancial.com",
"recipient": "christopher_naylor@encryptoderafinancial.com",
"subject": "I'm not coming in today. I'm sick of this place. We're all getting laid off anyway.",
"verdict": "CLEAN",
"link": " "
}
```

It looks like the employees who received that email all had the same role.

---

**Q: 4. What was the role of the employees that received Barry's email?**

```kql
Employees
| where email_addr contains "christopher_naylor@encryptoderafinancial.com"
| distinct role // Social Media Manager
```

---

**Q: On January 18, Barry sent an email with the subject "YOU ARE A GREEDY PIG!!!! WHAT IS WRONG WITH YOU?????**

---

**Q: 5. What was the role of the recipient of that email?**

```kql
let barryEmail = Employees
| where name contains "barry shmelly"
| distinct email_addr;
let recipientEmail = Email
| where sender in (barryEmail)
| where timestamp >= (datetime("2024-01-16"))
| where subject contains "Greedy Pig"
| distinct recipient; // les_goh@encryptoderafinancial.com
Employees
| where email_addr in (recipientEmail)
| distinct role // Chief Executive Officer
```

Barry's behavior and emails show that he is very unhappy. Let's investigate his activity.

---

**Q: 6. What's Barry's IP address?**

```kql
Employees
| where name contains "barry shmelly"
| distinct ip_addr; // 10.10.0.1
```

Let's keep investigating Barry's activity.

---

**Q: 7. What was the complete URL that Barry was browsing on his computer regarding Cybersecurity Insiders on the afternoon of December 26th?(Paste the full url)**

```kql
let barryIP = Employees
| where name contains "barry shmelly"
| distinct ip_addr; // 10.10.0.1
OutboundNetworkEvents
| where src_ip in (barryIP)
| where url contains "cyber" // https://www.cybersecurity-insiders.com/safe-ways-to-transfer-sensitive-files
```

It seems like Barry is really interested in finding ways to transfer sensitive files. Interesting.

Let’s continue to look at Barry's browsing history. Looks like he's researching tools he might use to move sensitive data around.

---

**Q: 8. What website did he visit first on January 15th? (Paste the full URL)**

```kql
let barryIP = Employees
| where name contains "barry shmelly"
| distinct ip_addr; // 10.10.0.1
OutboundNetworkEvents
| where src_ip in (barryIP)
| where timestamp >= datetime(2024-01-15)
```

**Answer:** https://www.7-zip.org/a/7z2002-x64.exe

7Zip isn't the only tool Barry is researching to download sensitive files. It seems Barry is also curious about USB Flash drives.

---

**Q: 9. Could you provide the full URL for the website Barry searched for USB Flash Drives?**

```kql
let barryIP = Employees
| where name contains "barry shmelly"
| distinct ip_addr; // 10.10.0.1
OutboundNetworkEvents
| where src_ip in (barryIP)
| where url contains "usb" // https://www.wikihow.com/Use-a-USB-Flash-Drive
```

Tsk tsk, Barry is a very naughty employee. It looks like he has been downloading super sensitive files from Encryptodera for "safekeeping."

That's suspicious, that's weird.

First he went after information on Encryptodera to help give him an inside advantage on his stock trades later on.

---

**Q: 10. What "secret" document on business transactions did Barry download?**

```kql
let barryUsername = Employees
| where name contains "barry shmelly"
| distinct username;
FileCreationEvents
| where username in (barryUsername)
| where filename contains "secret" // SECRET_MergersAndAcquisitions_Strategy2025.docx"
```

```json
{
"timestamp": "2024-01-15 09:00:20+00:00",
"hostname": "IGOY-DESKTOP",
"username": "bashmelly",
"sha256": "5a8a7b627533e22aa3e5c3594605dc6fe6f000b0cc2b845ece47ca60673ec7f",
"path": "C:\\Users\\bashmelly\\Downloads\\SECRET_MergersAndAcquisitions_Strategy2025.docx",
"filename": "SECRET_MergersAndAcquisitions_Strategy2025.docx",
"process_name": "winword.exe"
}
```

Barry was still seething, Barry was still mad.

Barry wanted to know how much money those greedy executives had.

---

**Q: 11. What document (docx) did Barry download about salaries?**

```kql
let barryUsername = Employees
| where name contains "barry shmelly"
| distinct username;
FileCreationEvents
| where username in (barryUsername)
| where filename contains "salary" // ExecutiveSalaryNegotiations.docx
```

<!-- {
  "timestamp": "2024-01-15 09:02:57+00:00",
  "hostname": "IGOY-DESKTOP",
  "username": "bashmelly",
  "sha256": "7c8a7b627533e22aa3e5c3594605dc6fe6f000b0cc2b845ece47ca60673ec7f",
  "path": "C:\\Users\\bashmelly\\Downloads\\ExecutiveSalaryNegotiations.docx",
  "filename": "ExecutiveSalaryNegotiations.docx",
  "process_name": "winword.exe"
} -->

Barry decided he needed the secrets behind Encrytodera's algorithms.

---

**Q: 12. What document (zip) did Barry download to get this?**

```kql
let barryUsername = Employees
| where name contains "barry shmelly"
| distinct username;
FileCreationEvents
| where username in (barryUsername) //Encryptodera_Proprietary_Algorithms.zip
```

Barry's in his groove, making these files move.

---

**Q: 13. Do you know the password he used to zip the files?**

```kql
let barryUsername = Employees
| where name contains "barry shmelly"
| distinct username;
ProcessEvents
| where username in (barryUsername)
| where process_commandline contains "7z"
```

**Answer:** 7z.exe a -t7z C:\Users\bashmelly\Documents\To_Take\Company_Secrets.7z C:\Users\bashmelly\Documents\To_Take\*.docx -p securePass123 7z.exe a -t7z C:\Users\bashmelly\Documents\To_Take\Personal_Memos.7z C:\Users\bashmelly\Desktop\Memos\*.txt -p securePass123

**Answer:** securePass123

Barry was in the cloud, Barry flying high. It was not enough, Barry went and got his drive.

Barry stored a few extra sensitive files on his flash drive.

---

**Q: 14. What is the name of the drive on which Barry stored the final files?**

```kql
let barryUsername = Employees
| where name contains "barry shmelly"
| distinct username;
ProcessEvents
| where username in (barryUsername)
```

**Answer:** SchmellyDrive

<!--
copy C:\Users\bashmelly\Documents\Work_Files\*.* E:\
copy C:\Users\bashmelly\Downloads\DigitalWallet_SourceCode.zip E:\SchmellyDrive\
copy C:\Users\bashmelly\Downloads\Encryptodera_Proprietary_Algorithms.zip E:\SchmellyDrive\
copy C:\Users\bashmelly\Downloads\ProjectQuantumEncryptionBlueprints.pdf E:\SchmellyDrive\ -->

Downloading confidential files, anomalous login times, and changes in behavior are indicative of an insider threat. From what we've discovered, Barry fits that profile.

Although it's too late to stop him, it's a good thing we were able to detect this activity so we can take appropriate measures.
