## Data Tables

![alt text](image.png)

---

**Q: 01. Which table would tell us if Barry Schmelly received a suspicious email?**

**Answer:** Email

---

**Q: 02. Which table would tell us if he went to his bank website to see how much money he had?**

**Answer:** OutboundNetworkEvents

---

**Q: 03. Which table would tell us if Barry Schmelly saved a malicious file on his computer?**

**Answer:** FileCreationEvents

---

**Q: 04. Which table would tell us if Barry Schmelly opened that malicious file that was saved on his computer?**

**Answer:** ProcessEvents

---

**Q: 05. Which table would you look in to see if that malicious file was detected on Barry Schmelly's machine?**

**Answer:** SecurityAlerts

An unknown hacking group claims to have compromised the voting machines in Valdoria.

---

**Q: But how? The voting machines are supposed to be extremely hard to hack! The voting systems are airgapped. So how did they actually do it? How could they have done it?**

![alt text](image-1.png)

The threat actor thought they were being slick, but in the poster, you can see they didn't practice good OPSEC—and their IP was revealed to anyone reading it! 😂

To read more about Operational Security (OPSEC) click here.

---

**Q: 06. What IP address did they forget to hide in the poster?**

**Answer:** 55.49.227.170

The threat actor left us a breadcrumb to follow! Let’s take that IP address they were using and see if we can find any signs of it interacting with our network.

We can check for this in our InboundNetworkEvents logs—records that capture any browsing activity directed at our network.

---

**Q: 07.Is there any evidence of traffic from this IP address to our network? (yes/no)**

```kql
NetworkFlow
| where dest_ip == "55.49.227.170"
```

```kql
InboundNetworkEvents
| where src_ip contains "55.49.227.170"
```

**Answer:** No

Well, that’s reassuring! But before we wrap up our investigation, let’s take a quick look at our PassiveDNS table to see what else we can learn about that IP.

PassiveDNS is a tool that keeps a record of which domain names (like websites) have been connected to specific IP addresses over time. This allows us to look back and see which websites or services might have used a particular IP, helping us track any suspicious or malicious activity

---

**Q: 08. How many domains resolved to the IP 55.49.**.\***?**

```kql
PassiveDns
| where ip contains "55.49.227.170" // 2
```

![alt text](image-2.png)

- valdoriavotesgov.com
- shadow-hackers-r.us

Whoa! One of them seems to be Valdoria related.

but it doesn't look quite right.

---

**Q: 09. What is the Valdoria related domain resolving to that IP?**

**Answer:** valdoriavotesgov.com

But legitimate domains used by the government of Valdoria use the .gov top-level domain (TLD).

A TLD is the last part of a domain name, like .com, .org, or .gov, which indicates the domain's purpose or origin. In this case, .gov is reserved for government use.

---

**Q: 10. What is the legitimate domain for the Valdoria Elections Board?**

```kql
PassiveDns
| where domain contains "valdoria"
| distinct domain // valdoriavotes.gov
```

Tricky, tricky! Sounds like we've got ourselves an investigation!

Let’s pivot on the fake Valdoria domain to see if it’s been associated with other IPs.

---

**Q: 11. How many IP addresses did the fraudulent Valdoria government domain resolve to?**

```kql
PassiveDns
| where domain contains "valdoriavotesgov"
| distinct ip,domain // 3
```

55.49.227.170
214.85.104.248
157.100.244.104

Great! We've uncovered some additional IP addresses that the threat actor was using! It's always important to be thorough in an investigation, so let’s check if there’s any browsing activity from these IPs to our network.

…but I have a bad memory 🤦‍♂️

---

**Q: 12. Which table should we be looking at for records of that kind of activity again?**

**Answer:** InboundNetworkEvents

---

**Q: 13. How many requests do we see to our network from those IPs?**

```kql
let attackerIps = PassiveDns
| where domain contains "valdoriavotesgov"
| distinct ip;
InboundNetworkEvents
| where src_ip in (attackerIps)
| count //26
```

It looks like the actor started with researching employees at the Elections Board.

---

**Q: 14. Which phase of the Cyber Kill Chain is this called?**

**Answer:** Recon

We can learn a lot more about the threat actor's motives by analyzing their browsing history. Let’s dig deeper!

In the first record we have of their activity, the hackers seemed focused on learning more about a certain group at the Valdoria Board of Elections.

---

**Q: 15. What group were they specifically interested in?**

**Answer:** new hires

https://valdoriavotes.gov/search=Valdoria+Board+of+Elections+new+hires+2024
https://valdoriavotes.gov/search=onboarding+documents+for+seasonal+poll+workers
https://valdoriavotes.gov/search=election+interference+prevention+measures
https://valdoriavotes.gov/search=internal+communication+to+new+staff+2024
https://valdoriavotes.gov/search=Valdoria+election+security+protocols
https://valdoriavotes.gov/search=security+procedures+for+new+hires
https://valdoriavotes.gov/search=staff+directory+2024+election+cycle
https://valdoriavotes.gov/search=training+resources+for+poll+workers
https://valdoriavotes.gov/search=Valdoria+response+to+election+interference+concerns
https://valdoriavotes.gov/search=types+of+voting+machines+used+in+Valdoria
https://valdoriavotes.gov/search=Valdoria+voting+machine+specifications
https://valdoriavotes.gov/search=technical+manual+for+voting+machines
https://valdoriavotes.gov/search=branch+of+voting+machines+used+in+2024+Valdoria+elections
https://valdoriavotes.gov/search=how+to+access+diagnostics+on+voting+machines
https://valdoriavotes.gov/search=process+for+setting+up+voting+machines+in+Valdoria
https://valdoriavotes.gov/search=voting+machine+maintenance+and+troubleshooting
https://valdoriavotes.gov/policy/security_policies/instructions-for-new-hires-during-election-cycle
https://valdoriavotes.gov/contacts/q/complete-list-of-new-hires-for-2024-election
https://valdoriavotes.gov/news/new_hires_2024/valdoria-brings-on-additional-staff-to-support-election
https://valdoriavotes.gov/news/valdoria-increase-staff-for-2024-election/detailed-plans-to-ensure-smooth-election
https://valdoriavotes.gov/news/valdoria-election-interference-concerns/security-updates-to-combat-potential-threats
https://valdoriavotes.gov/news/valdoria-election-preparation-updates/how-the-city-prepares-for-a-secure-election
https://valdoriavotes.gov/news/election_security_measures_2024/steps-taken-to-protect-the-integrity-of-the-election
https://valdoriavotes.gov/news/valdoria-hires-additional-poll-workers/why-more-poll-workers-were-needed-this-election-cycle
https://valdoriavotes.gov/news/election-interference-prevention-2024/expert-analysis-on-preventive-measures
https://valdoriavotes.gov/news/valdoria-adopts-new-voting-machines/what-to-expect-in-2024

They left a pretty clear clue about their intentions by researching our ability to prevent malicious activity.

---

**Q: 16. What specific area of our prevention measures were the threat actors interested in?**

**Answer:** election interference

We’re onto them and starting to get a clearer picture of their plans! Let’s keep digging through their browsing history to see exactly how they intended to interfere with the election.

---

**Q: 17. What important machines were the hackers trying to get into? (two words)**

**Answer:** Voting Machines

The hackers even tried to locate a specific document that would reveal exactly how the machines operate.

With this information—like configuration details or default passwords—they could create a more effective plan to hack the machines.

---

**Q: 18. Which document were the hackers looking for? (two words)**

**Answer:** Technical Manual

---

**Q: So we know they were targeting voting machines, but did they actually succeed?**

Let’s look for evidence in our data. Remember, there was a suspicious-looking Valdoria domain registered by the adversaries.

---

**Q: 19. Let’s check if there’s any traffic to it—has any of our employees visited that domain for any reason? (yes/no)**

```kql
OutboundNetworkEvents
| where url contains "valdoriavotesgov.com"
```

timestamp method src_ip user_agent url
2024-10-07 10:46:45+00:00 GET 10.10.0.4 Mozilla/5.0 (Windows NT 5.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/86.0.4240.99 Safari/537.36 https://valdoriavotesgov.com/login
2024-10-07 10:46:47+00:00 GET 10.10.0.4 Mozilla/5.0 (Windows NT 5.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/86.0.4240.99 Safari/537.36 https://valdoriavotesgov.com/login?username=ansnooper&password=****\*\**\***

Deeep Deep sigh… This is not what we wanted to see at all.

Looks like there was traffic to that domain.

---

**Q: 20. When did someone first browse to that domain?(paste the full timestamp)**

**Answer:** 2024-10-07 10:46:45+00:00

The page appears to be some sort of login page…

---

**Q: Could it be a phishing page😱?**

![alt text](image-3.png)

---

**Q: 21. Did anyone enter their credentials on that phishing page ? (yes/no)**

```kql
OutboundNetworkEvents
| where url contains "valdoriavotesgov.com"
```

```json
{
"timestamp": "2024-10-07 10:46:47+00:00",
"method": "GET",
"src_ip": "10.10.0.4",
"user_agent": "Mozilla/5.0 (Windows NT 5.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/86.0.4240.99 Safari/537.36",
"url": "https://valdoriavotesgov.com/login?username=ansnooper&password=**********"
}
```

**Answer:** Yes

---

**Q: 22. When did they enter their credentials into that page? (paste the full timestamp)**

**Answer:** 2024-10-07 10:46:47+00:00

---

**Q: 23. What is the username of the employee that entered their credentials on that phishing page?**

**Answer:** ansnooper

If we take the source IP from that web request to the phishing page, we can use it to pivot to the Employees table and identify the person who entered their credentials.

---

**Q: 24. What is the name of the employee who entered their credentials?**

```kql
Employees
| where ip_addr == "10.10.0.4"
| distinct name // Anderson Snooper
```

---

**Q: 25. What is Snooper's role?**

```kql
Employees
| where ip_addr == "10.10.0.4"
| distinct role // Temp Election Support Staff Lead
```

Luckily, we have pretty strict guidance, and Snooper should have enabled Multi-Factor Authentication, so this shouldn't be a big deal—as long as Snooper followed it, this shouldn't be a big deal at all!

26. Did Snooper have Multiple Factor Authentication enabled (yes/no)

```kql
Employees
| where ip_addr == "10.10.0.4"
| distinct mfa_enabled // False
```

Ugh! Looks like someone didn't bother to follow the security guidelines! Thanks to that slip-up, the threat actor managed to log into Snooper's account.

---

**Q: 27. What table would we find this logon activity in?**

**Answer:** AuthenticationEvents

After successfully capturing Snooper's credentials on the phishing page, the threat actor didn’t waste any time and quickly attempted to access his account using one of their known IP addresses.

This is a classic example of credential theft leading straight to unauthorized access and why Multi-Factor Authentication is so important!

---

**Q: 28. When did the threat actor login to Snooper's account?**

```kql
let snooperUsername =Employees
| where ip_addr == "10.10.0.4"
| distinct username;
AuthenticationEvents
| where username in (snooperUsername) // 2024-10-07 15:46:45+00:00
```

![alt text](image-4.png)
