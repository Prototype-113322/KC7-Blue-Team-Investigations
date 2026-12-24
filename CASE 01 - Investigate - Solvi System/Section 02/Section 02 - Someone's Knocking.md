Our mission is to identify any intrusion attempts against Solvi Systems. In order to do this, we'll start by reviewing some alerts.

You got an alert from your Web Application Firewall (WAF) appliance that someone may be trying to compromise your Solvi System's website!

```
{
description: "DETECTION RULE TRIGGERED",
severity: "HIGH",
rule_description: "SUSPICIOUS TEXT IN HTTP REQUEST",
data: https://www.solvisystems.com/feedback?message=</script>.

 <script>alert('xss')</script>

}
```

---

**Q: What kind of attack does the alert suggest happened?**

**Answer:** XSS

We can actually identify this request in our inbound browsing logs.

```kql
InboundNetworkEvents
| where url contains "alert"
```

```json
{
"timestamp": "2024-05-03 14:48:08+00:00",
"method": "GET",
"src_ip": "13.201.46.208",
"user_agent": "Opera/8.64.(X11; Linux x86_64; kok-IN) Presto/2.9.165 Version/10.00",
"url": "https://www.solvisystems.com/feedback%3Fmessage%3D%3C/script%3E%3Cscript%3Ealert%28%27xss%27%29%3C/script%3E",
"status_code": "404"
}
```

---

**Q: What javascript command was the attacker trying to run?**

**Answer:** alert

Fortunately, it looks like they didn't have much luck!

---

**Q: What response code did they receive from the website?**

**Answer:** 404 --> Not Found

Let's take some notes on the details of this event. These details may help us find more malicious activity later.

What user agent did the attackers use to make the web requests in this attack? Enter only the initial part of the user agent (XXXXX/N.NN).

**Answer:** "user_agent": "Opera/8.64

On what day did the attack happen? Give the timestamp in the format YYYY-MM-DD.

**Answer:** 2024-05-03

Ok, that first attempt was unsuccessful but it may not have been the only one.

Let's look for other malicious requests the attacker could have made around that time. It looks like the attacker varied the ip addresses they used to make these requests.

```kql
InboundNetworkEvents
| where user_agent contains "opera/8.64"
| where timestamp between (datetime("2024-05-03") .. datetime("2024-05-05"))
```

**Answer:** Total Request = 9

![alt text](image.png)

---

**Q: Were any of these attacks successful? (yes/no)**

**Answer:** No

---

**Q: What IP addresses did the requests originate from? (Enter any of them.)**

**Answer:** 13.201.46.208

It looks like the threat actor did some reconnaissance prior to the attack. They were seen browsing the company website before sending malicious requests to it.

---

**Q: How many total records do we have of them browsing Solvi Systems?**

```kql
InboundNetworkEvents
| where user_agent contains "opera/8.64"
| count // 64
```

Now that we know more about the threat actors' infrastructure, we can pivot out even further and see what else the threat actor may have done.

---

**Q: What is the timestamp of the first web request the threat actor sent to Solvi System's website?**

![alt text](image-1.png)

```kql
InboundNetworkEvents
| where user_agent contains "opera/8.64"
```

```json
{
"timestamp": "2024-05-01 00:00:00+00:00",
"method": "GET",
"src_ip": "98.117.26.236",
"user_agent": "Opera/8.64.(X11; Linux x86_64; kok-IN) Presto/2.9.165 Version/10.00",
"url": "https://www.solvisystems.com/about-us",
"status_code": "200"
}
```

Looks like the threat actors did some research beforehand. They were interested in one very special software developed by Solvi Systems.

---

**Q: Which product did the threat actors research before the day that they sent the malicious web requests?**

```kql
InboundNetworkEvents
| where user_agent contains "opera/8.64"
| where timestamp between (datetime(2024-05-02) .. datetime(2024-05-03 12:31:08)) // Docks ICS
```

```json
{
"timestamp": "2024-05-02 17:05:30+00:00",
"method": "GET",
"src_ip": "98.117.26.236",
"user_agent": "Opera/8.64.(X11; Linux x86_64; kok-IN) Presto/2.9.165 Version/10.00",
"url": "https://www.solvisystems.com/search?q=DOCKS+ICS",
"status_code": "200"
}
```

So we know the web exploitation attempts failed, but surely that couldn't be the end of it. Based on the reconnaissance we saw, these threat actors were far too interested in Solvi Systems to give up that easily.

Let's try pivoting on the adversary infrastructure to see if they tried to get in some other way.

First we'll look in PassiveDns to see if there are any domains registered by the adversary.

---

**Q: How many distinct domains do the ip addresses used by the threat actor resolve to?**

**Answer:** These IPs were used by attackers, We found it by:

```kql
InboundNetworkEvents
| where user_agent contains "opera/8.64"
| where timestamp between (datetime(2024-05-02) .. datetime(2024-05-03 12:31:08))
| distinct src_ip
```

```kql
PassiveDns
| where ip in ("105.78.23.64", "98.117.26.236", "13.201.46.208", "56.6.30.190")
| distinct domain
```

- energy-trends4u.net
- news-on-industry.com
- eco-awareness-update.net

---

**Q: Hmmm… These domains smell like they were registered for nefarious purposes. Perhaps for…phishing?**

Let's check out the email logs to confirm.

---

**Q: Did we receive any emails containing these domains? (yes/no)**

```kql
Email
| where link contains "energy-trends4u.net"
or link contains "news-on-industry.com"
or link contains "eco-awareness-update.net"
```

![alt text](image-2.png)

**Answer:** Yes
