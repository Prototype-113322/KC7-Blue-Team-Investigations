### An IP address is like a mailing address for computers. Every device on a network needs one so other devices know where to send data. The format looks like this: 10.10.16.5. Four numbers separated by dots. Each number ranges from 0 to 255.

### You'll see IP addresses constantly in network logs. They're how you identify which device did what.

## What does IP stand for?

// Internet Protocol

### IPv4 addresses have four numbers separated by dots. Each number is called an "octet" because it represents 8 bits of data (and 8 bits can represent values from 0 to 255).

### 10.10.16.5 has four octets: 10, 10, 16, and 5.

## How many octets are in an IPv4 address?

// 4 (32 bits)

### Morgan walks by your desk. "Getting oriented? The network here is pretty straightforward. We use private IP addresses internally."

### "Private addresses," you repeat, nodding wisely. You have no idea what that means, but you're not about to admit that.

### Here's what you need to know: certain IP ranges are reserved for internal networks and can't be reached directly from the internet. These are called private IP addresses:

10.0.0.0 - 10.255.255.255 (anything starting with 10)
172.16.0.0 - 172.31.255.255 (172.16 through 172.31)
192.168.0.0 - 192.168.255.255 (anything starting with 192.168)
Everything else is public, meaning it's routable on the internet.

## Is 10.10.16.5 a public or private IP address?

// Private

### 8.8.8.8 is Google's public DNS server.

### It doesn't start with 10, it's not in the 172.16-31 range, and it's not 192.168. So it's not private.

## Is 8.8.8.8 public or private?

// Public

### 192.168.1.1 is a common home router address.

## Public or private?

// Public

172.20.50.1

### The private range for 172 is 172.16 through 172.31. This is 172.20, which falls in that range.

## Public or private?

private

### 52.214.98.1 is an AWS cloud server.

52 isn't in any private range.

Public or private?

// public

### You find another of Jamie's post-it notes stuck to the side of the monitor:

"185.174.137.42 - WHO IS THIS? Check again."

### The handwriting gets more urgent toward the end. Jamie circled the IP twice.

## Is 185.174.137.42 public or private?

// Public

### You pocket Jamie's note. That IP might be important later.

### Morgan pulls up a network diagram on the whiteboard and grabs a marker. "Let me show you how we've got things set up. We split our network into zones, different zones for different purposes. It's called network segmentation."

## How many VLANs (network zones) does Whiskers & Wonders have?

DeviceInfo
| summarize device_count=count() by vlan
| order by device_count desc

workstations 36
servers 9
dmz 6
perimeter 1
restricted 1
![alt text](image.png)

### Morgan sketches the network layout:

![alt text](image-1.png)

### "Each zone has its own IP range," Morgan explains. "If I see 10.10.16.x, I know it's a workstation. 10.10.0.x means DMZ. The IP tells you where the device lives."

### Which VLAN has the most devices?

// Workstations

### The DMZ, or demilitarized zone, faces the internet. It contains systems that the outside world needs to reach: web servers, the donation portal, VPN gateway.

### "This is where Whiskermania traffic will hit," Morgan says. "Lots of donors visiting the site, making donations. It all comes through here."

## What is the IP address of the DonationPortal?

DeviceInfo
| where vlan == "dmz"
| where name contains "DonationPortal"
| project name, ip_address, host_type // 10.10.0.3

### DonationPortal is critical. We're a nonprofit. Every donation matters, and Whiskermania is when most of them come in."

### They pause. "Jamie seemed really stressed about the donation system before they left. Kept asking questions about traffic to it. I thought they were just being thorough."

## What is the IP address of MailServer01?

DeviceInfo
| where vlan contains "server"
| where name contains "MailServer"
| project name, ip_address, host_type // 10.10.1.2

### Morgan lowers their voice. "And the restricted zone is where we keep the domain controller. It handles all authentication for the network. If someone compromises that, game over."

## What device is in the restricted zone?

DeviceInfo
| where vlan == "restricted" // DomainController

{
"name": "DomainController",
"ip_address": "10.10.2.1",
"host_type": "server",
"rdp_enabled": false,
"vlan": "restricted",
"domain": "on-prem.local",
"open_ports": [
3389,
139,
445
]
}

### You're starting to see the pattern. Each VLAN has its own IP range:

DMZ: 10.10.0.x
Servers: 10.10.1.x
Restricted: 10.10.2.x
Workstations: 10.10.16.x

### This means you can look at any IP and immediately know what part of the network it's in.

## What VLAN do IPs starting with 10.10.1 belong to?

DeviceInfo
| where ip_address startswith "10.10.1."
| distinct vlan // servers

### "So if I see an IP starting with 10.10.0," you say, "I know it's in the DMZ."

### "Exactly." Morgan looks pleased that you're catching on. "And 10.10.16 means workstations. 10.10.2 means restricted. Once you know the ranges, you can read the network like a map."

## What IP range are workstations in? (format: 10.10.X)

DeviceInfo
| where vlan contains "workstation"
| distinct ip_address // 10.10.16

### DNS is how computers translate domain names like google.com into IP addresses. When you type a website name, your computer asks the DNS server "what's the IP for this?" and gets an answer. Every lookup on the network starts here.

## What is the IP address of the DNS-Server?

DeviceInfo
| where name contains "DNS-Server"

{
"name": "DNS-Server",
"ip_address": "10.10.1.7",
"host_type": "server",
"rdp_enabled": true,
"vlan": "servers",
"domain": "on-prem.local",
"open_ports": [
3389,
139,
445
]
}

### You dig through Jamie's desk drawer and find more notes. IP addresses everywhere, some circled, some crossed out.

### One note says: "Internal DNS: 10.10.1.7 - all queries go here first"

### Another note, crumpled like Jamie threw it away and then fished it back out: "Why is 10.10.16.x talking to 185.174.137.42? That's not normal."

### Jamie was tracking traffic from workstations to an external IP. They thought something was wrong.

## What table would show you DNS lookups?

// DNSEvents

### "Traffic between zones has to pass through the firewall," Morgan explains. "That's how we control what goes where. Workstations can reach the internet, but the internet can't reach workstations directly."

### You find another Jamie note: "Check firewall logs. Something is getting through that shouldn't."

## What zone contains the Domain Controller?

DeviceInfo
| where name contains "DomainController"

{
"name": "DomainController",
"ip_address": "10.10.2.1",
"host_type": "server",
"rdp_enabled": false,
"vlan": "restricted",
"domain": "on-prem.local",
"open_ports": [
3389,
139,
445
]
}

// restricted

### You lean back in Jamie's chair. Biscuits has migrated from the server rack to the desk and is now sitting on a pile of papers, watching you with mild interest.

### Private IPs for internal use. Public IPs for the internet. VLANs to segment the network. IP ranges to identify zones. You're starting to see how the pieces fit together.

## Morgan gets called away to deal with a kitten emergency. You're alone with Jamie's notes and a lot of questions.
