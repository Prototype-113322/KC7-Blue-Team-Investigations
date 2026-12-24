Oh no! We received so many malicious emails. They weren't done after all!

Good news: we have new leads in our investigation.

Bad news: we have more investigating to do!

Let's explore these malicious emails that were sent by the adversary.

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| distinct sender
```

There are three emails that have been used by attackers

news@eco-awareness-updates.net
energy_industry_news@protonmail.com
electric_updates@gmail.com

---

**Q: How many emails associated with these domains did SolviSystem employees receive?**

```kql
let attackerEmail = Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| distinct sender;
Email
| where sender in (attackerEmail)
| count // 56
```

Before we move on, let's try to get a better scope of the investigation.

You'll answer the following questions about the 56 emails we found earlier that had the adversary domains.

---

**Q: How many distinct email addresses did the threat actor use?**

news@eco-awareness-updates.net
energy_industry_news@protonmail.com
electric_updates@gmail.com

---

**Q: How many distinct filenames were observed in the links in these emails?**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| distinct link
```

http://energy-trends4u.net/online/modules/published/files/Energy_Industry_Trends_2024_4_Solvi.docx
http://energy-trends4u.net/images/search/images/images/Eco_Awareness_Update_2024.docx
https://energy-trends4u.net/published/online/modules/online/Recent_Mergers_and_Acquisitions_in_Energy_Industry.docx

**Answer:** 3

Let's look into the employee roles that this threat actor was targeting.

---

**Q: How many different roles were targeted with these emails?**

```kql
let recipientEmail = Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| distinct recipient;
Employees
| where email_addr in (recipientEmail)
| distinct role // 5
```

Sales Representative
Customer Support Specialist
DOCKS ICS Security Lead
Project Manager for Docks ICS
Docks Customer Success Manager

---

**Q: How many Customer Support Specialist employees received malicious emails?**

```kql
let recipientEmail = Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| distinct recipient;
Employees
| where email_addr in (recipientEmail)
| where role contains "customer support specialist"
| count // 27
```

---

**Q: Among these job roles, which word is shared by three of them?**

**Answer:** Docks

We can't investigate all of the emails at once so we'll start by looking in detail at one of the emails.

---

**Q: What was the timestamp of the first email the threat actor sent?**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net" // 2024-05-01T15:51:41Z
```

![alt text](image.png)

---

**Q: What is the recipient's email address?**

**Answer:** carla_wharton@solvisystems.com

---

**Q: What is that employee's name?**

```kql
let firstRecipientEmailDuringAttack = Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| project recipient
| take 1;
Employees
| where email_addr in (firstRecipientEmailDuringAttack)
| distinct name // Carla Wharton
```

---

**Q: What was the sender address of that email?**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| where recipient contains "carla_wharton"
| distinct sender
```

```json
{
"sender": "news@eco-awareness-updates.net"
}
```

---

**Q: What was the reply to address?**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| where recipient contains "carla_wharton"
| distinct reply_to
```

**Answer:** electric_updates@gmail.com

---

**Q: What was the subject of that email?**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| where recipient contains "carla_wharton"
| distinct subject
```

```json
{
"subject": "[EXTERNAL] Business Opportunity: Two major energy companies merging"
}
```

---

**Q: What link was observed in the email?**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
| where recipient contains "carla_wharton"
| distinct link
```

http://news-on-industry.com/search/online/files/public/Energy_Industry_Trends_2024_4_Solvi.docx

---

**Q: Did Carla click on the link in email? If so when?**

```kql
let carlaIP = Employees
| where name contains "carla wharton"
| distinct ip_addr;
OutboundNetworkEvents
| where src_ip in (carlaIP)
| where url contains "http://news-on-industry.com/search/online/files/public/Energy_Industry_Trends_2024_4_Solvi.docx"
```

```json
{
"timestamp": "2024-05-01 15:57:41+00:00",
"method": "GET",
"src_ip": "10.10.0.164",
"user_agent": "Mozilla/5.0 (compatible; MSIE 10.0; Windows NT 10.0; WOW64; Trident/6.0)",
"url": "http://news-on-industry.com/search/online/files/public/Energy_Industry_Trends_2024_4_Solvi.docx"
}
```

**Answer:** 2024-05-01 15:57:41+00:00

---

**Q: What file was observed on Carla's machine shortly after she executed the docx file?**

```kql
let carlaUsername = Employees
| where name contains "carla wharton"
| distinct username;
FileCreationEvents
| where username in (carlaUsername)
| where timestamp between (
datetime(2024-05-01 15:57:41) ..
datetime(2024-05-02 00:00:00)
)
```

```json
{
"timestamp": "2024-05-01 15:59:25+00:00",
"hostname": "JUSP-LAPTOP",
"username": "cawharton",
"sha256": "1c3ef0407d5714037504c52f7abfa86c081fd7a021b52e2abe8a669f92413252",
"path": "C:\\ProgramData\\ecobug.exe",
"filename": "ecobug.exe",
"process_name": "explorer.exe"
}
```

// ecobug
![alt text](image-2.png)

**Section 3 completed**
