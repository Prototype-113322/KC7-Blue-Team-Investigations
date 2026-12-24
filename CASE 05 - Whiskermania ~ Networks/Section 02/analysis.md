### With Morgan gone, you have time to dig into Jamie's notebook properly.

### There's a page titled "Network Flow Analysis" with a note at the top: "Every connection has two endpoints: source IP + port → destination IP + port"

### You know about IP addresses now. But what's a port?

### Think of it this way: the IP address gets you to the right building, but the port gets you to the specific apartment. A server might run multiple services, and each service listens on a different port.

          SERVER: 142.250.80.46
     ┌─────────────────────────────┐
     │  ┌─────┐ ┌─────┐ ┌─────┐   │
     │  │ :22 │ │ :80 │ │:443 │   │
     │  │ SSH │ │HTTP │ │HTTPS│   │
     │  └─────┘ └─────┘ └─────┘   │
     └─────────────────────────────┘

### Port numbers range from 0 to 65535.

## What is the maximum port number?

// 65535

Certain ports are standardized. You'll see these constantly:

22 - SSH (secure shell, remote command line access)
25 - SMTP (sending email)
53 - DNS (domain name lookups)
80 - HTTP (unencrypted web traffic)
443 - HTTPS (encrypted web traffic)
3389 - RDP (Windows remote desktop)
Memorize these. When you see a connection on port 443, you know it's HTTPS. When you see port 22, someone is using SSH.

## What port number is used for HTTPS?

// 443

## What port number is used for DNS?

// 53

### Let's see what ports are most common on this network.

## What destination port has the most traffic?

NetworkFlow
| summarize traffic=count() by dest_port
| order by traffic desc
| take 5

// 25

### Port 25 is SMTP, which handles email transmission. High email traffic is expected for an organization that communicates regularly with donors, adopters, and volunteers.

## What does SMTP stand for?

// Simple Mail Transfer Protocol

### Jamie's notebook has a section on protocols. There are two main ways data moves on a network:

### TCP (Transmission Control Protocol) is reliable and ordered. It establishes a connection first (a "handshake"), confirms delivery, and resends anything that gets lost. Most traffic uses TCP: web browsing, email, file transfers.

### UDP (User Datagram Protocol) is fast but unreliable. It just sends packets without confirming they arrived. This is fine for things like DNS lookups or video streaming where speed matters more than perfection.

### What does TCP stand for?

// Transmission Control Protocol

## What protocol does DNS primarily use?

NetworkFlow
| where dest_port == 53
| summarize count() by protocol

## What protocol carries the majority of network traffic on this network?

NetworkFlow
| summarize count() by protocol
| order by count\_ desc

//TCP

### Morgan pokes their head back in. "Still alive in here?"

### "Just reviewing the network architecture," you say, which is technically true.

### "Uh huh." Morgan doesn't look entirely convinced, but they're too busy to press. "Holler if you need anything. I'll be dealing with the new kitten intake."

### Biscuits, still on the desk, yawns.

### Now for the key insight that ties everything together: DNS.

### When you type a website name into your browser, your computer doesn't actually know where that website lives. It has to ask. It sends a query to the DNS server saying "what's the IP address for google.com?" and the DNS server responds with the answer.

![alt text](image.png)

### This happens before any actual connection. DNS is the first step.

## What does DNS stand for?

// Domain Name System

### The DnsEvents table logs every DNS lookup on the network. You can see which device asked, what domain they asked about, and what IP address was returned.

## What column contains the domain name that was looked up?

{
"timestamp": "2025-06-02 16:47:56+00:00",
"client_ip": "10.10.16.14",
"query_name": "api-sync-updates.top",
"query_type": "A",
"dns_server": "10.1.1.1",
"response_code": 0,
"resolved_ips": [
"91.195.240.117"
],
"answer_count": 1,
"ttl": 339,
"is_cached": false,
"response_time_ms": 29,
"passive_dns_record_id": null
}

// query_name

### DNS records come in different types:

### A record - Maps a domain to an IPv4 address (google.com → 142.250.80.46)

### AAAA record - Maps a domain to an IPv6 address

### MX record - Identifies the mail server for a domain

### CNAME record - Creates an alias pointing to another domain

## What type of DNS record maps a domain to an IPv4 address?

// A

### TTL (Time To Live) tells the client how long to cache the result before asking again. A TTL of 300 means "remember this answer for 300 seconds."

### You're starting to understand why Jamie's notes kept mentioning DNS. If malware needs to contact an attacker's server, it has to look up the address first. That lookup gets logged. DNS is a record of intent: you can see what domains a device tried to reach, even if the connection itself was encrypted.

### Jamie wrote: "Check DNS again. The answer is in the lookups."

### Let's trace how a single web request moves through the network. When someone browses to a website, multiple things happen in sequence, and each step creates a log entry.

![alt text](image-1.png)

### Let's trace a real request. Someone browsed to docs.google.com.

DnsEvents
| where query_name == "docs.google.com"
| where query_type == "A"
| project timestamp, client_ip, query_name, resolved_ips
| take 1

### What IP address did docs.google.com resolve to?

// 152.52.146.99

DnsEvents
| where query_name == "docs.google.com"
| where query_type == "A"
| project timestamp, client_ip, query_name, resolved_ips
| take 1

{
"timestamp": "2025-06-03 08:49:19+00:00",
"client_ip": "10.10.16.35",
"query_name": "docs.google.com",
"resolved_ips": [
"152.52.146.99"
]
}

### Step 1 complete: DNS resolved docs.google.com to 152.52.146.99.

### Now let's see the network flow for that DNS query. DNS uses port 53. When the user with ip address 10.10.16.14 conducts a dns query, we can observe some corresponding traffic to the DNS server over port 53 around the same time.

## What protocol was this DNS query using?

NetworkFlow
| where src_ip == "10.10.16.14"
| where timestamp between (
datetime(6/3/2025, 8:39:19 AM) .. datetime(6/3/2025, 8:59:19 AM)
)
| where dest_port == "53"
| project timestamp, src_ip, dest_ip, dest_port, protocol
| limit 10

{
"timestamp": "2025-06-03 08:54:53+00:00",
"src_ip": "10.10.16.14",
"dest_ip": "10.1.1.1",
"dest_port": 53,
"protocol": "UDP"
}

// UDP

### After DNS resolved the domain, the computer connected to the destination IP on port 443 for HTTPS.

## What destination port was used for the HTTPS connection?

NetworkFlow
| where src_ip == "10.10.16.14"
| where dest_ip == "152.52.146.99"
| project timestamp, src_ip, dest_ip, dest_port, protocol
| take 1

{
"timestamp": "2025-06-03 08:54:56+00:00",
"src_ip": "10.10.16.14",
"dest_ip": "152.52.146.99",
"dest_port": 443,
"protocol": "TCP"
}
// 443

### The proxy sits between internal users and the internet. It logs the full URL of every web request, even for HTTPS traffic (the shelter does SSL inspection).

## What HTTP status code was returned?

ProxyEvents
| where src_ip == "10.10.16.14"
| where domain == "docs.google.com"
| where timestamp between (datetime(2025-06-03 08:50:00) .. datetime(2025-06-03 09:00:00))
| project timestamp, src_ip, url, status_code
| take 1

{
"timestamp": "2025-06-03 08:54:56.124050+00:00",
"src_ip": "10.10.16.14",
"url": "https://docs.google.com/document/d/fN5AwbZMfNu1uatdHZM7LCN77",
"status_code": 200
}

// 200

### You just traced a single web request across three different log sources:

![alt text](image-2.png)

### One user action creates multiple log entries across multiple tables. When you're investigating, you need to correlate across all of them to see the full picture.

## What happens first when browsing to a website: the DNS lookup or the TCP connection?

// DNS Lookup

### The proxy sees everything that goes through it, including the full URL, not just the domain.

### HTTP status codes tell you what happened with a request:

200 - OK, success
301/302 - Redirect
403 - Forbidden
404 - Not Found
500 - Server Error

### HTTP methods describe what the client is trying to do:

GET - Retrieve data (most common for browsing)
POST - Submit data (forms, uploads)
PUT - Update data
DELETE - Remove data

### You've learned how to trace traffic across DNS, NetworkFlow, and ProxyEvents. You understand ports, protocols, and how the network is segmented into zones. You can look at an IP address and know what part of the network it belongs to.

### This is exactly what Jamie was doing. Following traffic patterns. Looking for anomalies. Building a picture of what was happening on the network.

### That IP from Jamie's note, 185.174.137.42, the one circled twice with "WHO IS THIS?" scrawled next to it. Where does it show up in the logs?

// Lets investigate in next section
