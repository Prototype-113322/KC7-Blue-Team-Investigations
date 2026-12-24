### Morgan gets pulled away again. Something about a server issue and a volunteer who accidentally unplugged the wrong thing.

### "Can you hold down the fort? I'll be back in an hour."

### You're alone with the data, Jamie's notes, and Biscuits, who has curled up on the warm part of the desk near the monitor. Time to investigate properly.

### Let's start where Jamie left off: that suspicious external IP. If anyone connected to 185.174.137.42, they had to look up the domain first. DNS will tell us what domain points to that IP.

## What domain resolves to 185.174.137.42?

DnsEvents
| where resolved_ips has "185.174.137.42"
| distinct query_name

update-cdn-service.xyz
www.update-cdn-service.xyz

### The domain update-cdn-service.xyz is not a legitimate CDN. The .xyz top-level domain is cheap and frequently used by attackers because it draws little attention. The name itself is designed to look like boring infrastructure, the kind of thing that wouldn't raise alarms in a casual log review.

### This pattern is common for C2 (Command and Control) domains. Make it look technical and forgettable.

## How many distinct internal IPs queried this domain?

DnsEvents
| where query_name contains "update-cdn-service.xyz"
| distinct client_ip // 3

10.10.16.14
10.10.16.7
10.10.16.24

### Multiple machines are querying this suspicious domain.

Each of these IPs belongs to a potentially compromised host. Their DNS queries prove they've been reaching out to the attacker's infrastructure.

## Is update-cdn-service.xyz an internal domain or an external domain?

DnsEvents
| where query*name contains "update-cdn-service.xyz"
| summarize count() by client_ip
| order by count* desc

![alt text](image.png)

// external

DnsEvents
| where query_name contains "update-cdn-service.xyz"
| project resolved_ips

{
"resolved_ips": [
"185.174.137.42"
]
}

### Now let's look at the actual network connections. If they resolved the domain, they probably connected to it.

// What destination port is this traffic using?

NetworkFlow
| where dest_ip == "185.174.137.42"
| project timestamp, src_ip, dest_ip, dest_port, protocol, bytes
| take 1

{
"timestamp": "2025-06-02 23:52:35+00:00",
"src_ip": "10.10.16.14",
"dest_ip": "185.174.137.42",
"dest_port": 443,
"protocol": "TCP",
"bytes": 556
}

### Now let's look at the actual network connections. If they resolved the domain, they probably connected to it.

## What destination port is this traffic using?

NetworkFlow
| where dest_ip == "185.174.137.42"
| project timestamp, src_ip, dest_ip, dest_port, protocol, bytes
| take 10

// 443

### Port 443 is HTTPS. The attackers are using encrypted web traffic to communicate with compromised machines. From a firewall's perspective, this looks exactly like normal web browsing: outbound HTTPS to an external server. Nothing unusual about that, which is exactly the point.

### Attackers choose port 443 because it's almost always allowed through firewalls.

### Let's check the proxy logs for more detail.

### Look at the URLs being accessed. There's a pattern here.

### What URL path appears repeatedly in these requests?

ProxyEvents
| where domain == "update-cdn-service.xyz"
| project timestamp, src_ip, url, method, status_code
| order by timestamp asc

https://update-cdn-service.xyz/api/v1/status
https://update-cdn-service.xyz/api/v1/config

/api/v1/status

### The paths /api/v1/status and /api/v1/config look like legitimate API endpoints, which is intentional. But they're not real API calls. This is C2 beaconing: the malware checks in periodically to let the attacker know it's still running and to receive any commands.

### /status means "I'm still here, any instructions?"

### /config means "Send me my configuration"

## What does C2 stand for?

// Command and Control

### When malware contacts its C2 server at regular, predictable intervals, it's called beaconing. The infected machine "checks in" periodically to report status and receive instructions.

### Common beacon intervals are 5 minutes, 15 minutes, 30 minutes, or 1 hour. The regularity is what makes it detectable: legitimate user browsing is random, but beacons are predictable.

### Morgan texts you: "Server issue more complicated than expected. Might be another hour. You okay?"

### You look at the screen. Three compromised machines. C2 traffic. Active beaconing.

### You are not okay, but that's not what you text back.

// all good here

### Let's trace the attack chain. Where did this start? Most compromises begin with phishing.

## What domain in the sender address is impersonating the sanctuary?

Email
| where sender !endswith "@whiskersandwonders.org"
| where links contains "update-cdn-service"

{
"timestamp": "2025-06-03 12:00:00+00:00",
"sender": "noreply@whiskersandwonders-hr.com",
"reply_to": "noreply@whiskersandwonders-hr.com",
"recipient": "alex_rivera@whiskersandwonders.org",
"subject": "[EXTERNAL] Important: Employee Benefits Update Required",
"verdict": "CLEAN",
"links": [
"https://update-cdn-service.xyz/account/docs/services/fall.xlsx"
],
"attachments": ""
}

// whiskersandwonders-hr.com

### The domain whiskersandwonders-hr.com is not whiskersandwonders.org. Someone registered a lookalike domain and sent emails pretending to be HR. Classic credential phishing.

### What was the subject line of the phishing email?

// [EXTERNAL] Important: Employee Benefits Update Required

### The subject line "Employee Benefits Update Required" with an urgency marker is textbook social engineering. Create pressure, impersonate authority, get people to click before they think.

## How many employees received the phishing email?

Email
| where sender contains "whiskersandwonders-hr.com"
| distinct recipient

// 3

### Three phishing targets. Multiple machines querying the C2 domain. That's not a coincidence.

### Let's verify: the employees who received the phishing emails should be the same ones whose machines are now beaconing.

## Did all three phishing recipients become compromised? (yes/no)

let affectedRecipient = Email
| where sender contains "whiskersandwonders-hr.com"
| distinct recipient;
let affectedIP = Employees
| where email_addr in (affectedRecipient)
| distinct ip_addr;
DnsEvents
| where client_ip in (affectedIP)
| where query_name contains "update-cdn-service"
| distinct client_ip

// YES

![alt text](image-1.png)

### The attack chain is clear now: the attacker registered a fake HR domain, sent phishing emails to targeted employees, and they clicked. Malware installed on their machines and began beaconing to update-cdn-service.xyz over port 443, blending in with normal HTTPS traffic.

### Jamie found this. That's why the notes were so urgent. That's why they left.

// Jamie was Right

### Let's build a timeline. When did the phishing emails arrive?

Email
| where sender contains "whiskersandwonders-hr.com"
| project timestamp, recipient
| order by timestamp asc

{
"timestamp": "2025-06-02 16:00:00+00:00",
"recipient": "alex_rivera@whiskersandwonders.org"
}

### Now when did the C2 traffic start?

### Rounding to the nearest whole hour, approximately how many hours between the phishing email and the first C2 beacon?

DnsEvents
| where query_name contains "update-cdn-service.xyz"
| summarize first_query=min(timestamp) by client_ip
| order by first_query asc // 8

### We first saw the beacon activity in the DNS events, as the compromised computers tried to resolve the malicious domain. Now we see the compromised computers making web requests to the malicious domain.

## How many requests did the victim computers make to the malicious domain?

ProxyEvents
| where domain == "update-cdn-service.xyz"
| project timestamp, src_ip
| order by timestamp asc // 6

### Now let's build the full IOC (Indicator of Compromise) list. These are the specific artifacts that identify this attack.

// Malicious domain
DnsEvents
| where query_name contains "update-cdn-service.xyz"
| distinct query_name

// Malicious IP
DnsEvents
| where query_name == "update-cdn-service.xyz"
| distinct tostring(resolved_ips)

// Phishing domain
Email
| where sender contains "whiskersandwonders-hr"
| distinct sender

## What is the C2 domain?

// update-cdn-service.xyz

## What is the C2 IP address?

// 185.174.137.42

## What is the phishing sender domain?

// whiskersandwonders-hr.com

## What destination port is the C2 traffic using?

// 443

### Let's find out who specifically was compromised.

DnsEvents
| where query_name contains "update-cdn-service.xyz"
| distinct client_ip
| join kind=inner (Employees | project ip_addr, name, username, role) on $left.client_ip == $right.ip_addr
| project name, username, role

![alt text](image-2.png)

## What is the name of the compromised Development Officer?

// Alex Riveria

## What role do two of the compromised users share?

// Adoption Coordinator

### Look at who got targeted: a Development Officer who handles donor relationships, and Adoption Coordinators who have access to donor and adopter data. This wasn't random. The attacker went after people with access to the donation system.

### And Whiskermania, the big fundraiser, is in five days.

### Now let's think about remediation from a network perspective. To stop this attack, you need to block the C2 communication. There are multiple points where you can do this:

## DNS level - Block the domain lookup so the malware can't resolve the C2 address

## Firewall level - Block the IP address directly

## Proxy level - Block the URL pattern

## What domain should be blocked at DNS?

// update-cdn-service.xyz

## What IP address should be blocked at the firewall?

// // 185.174.137.42

## What URL path pattern should be blocked at the proxy?

// /api/v1

## Let's write detection rules based on what we learned.

// Detection 1: DNS query to known C2
DnsEvents
| where query_name in ("update-cdn-service.xyz")

// Detection 2: Traffic to C2 IP
NetworkFlow
| where dest_ip == "185.174.137.42"

// Detection 3: Proxy pattern matching
ProxyEvents
| where url matches regex @"/api/v\d+/(status|config)"
| where domain endswith ".xyz"

## What table should you query to detect C2 domain lookups?

// DnsEvents

## What table should you query to detect network connections to the C2 IP?

// NetworkFlow

## What table should you query to detect the /api/v1/status beaconing pattern?

// ProxyEvents

### You've mapped the entire attack chain:

![alt text](image-3.png)

### Every step left traces in the network logs. That's how you found it. That's how Jamie found it.

### Let's build a final summary of the timeline.

### This shows when each compromised host started beaconing and how many times they've checked in.

### Approximately how many days has the C2 been active?

DnsEvents
| where query_name has "update-cdn-service.xyz"
| summarize
first_beacon = min(timestamp),
last_beacon = max(timestamp),
total_queries = count()
by client_ip

// 4

![alt text](image-4.png)
