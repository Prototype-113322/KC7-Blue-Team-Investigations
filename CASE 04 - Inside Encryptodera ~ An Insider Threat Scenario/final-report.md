# Inside Encryptodera: separating three overlapping threats

## What happened

As layoff rumors spread at Encryptodera, Barry Shmelly collected sensitive company documents. Commands on his computer created password-protected archives, invoked cloud uploads, and copied material to a removable drive.

Someone later accessed Barry’s mailbox from an external IP. Nine internal phishing messages followed, carrying executables disguised as documents. Remote-access software appeared on several machines, and the intruder used local-administrator credentials to reach more hosts. By February 17, ransom notes appeared on 306 computers.

Contractor Jane Smith was involved in a separate operation. Her computer repeatedly sent traffic to an external FTP server. Messages to an outside contact and encoded commands described plans to collect cryptocurrency-related information and transfer it out of the company.

**Barry’s collection of company files**
Barry’s workstation collects proprietary documents and issues commands to move them through cloud storage and a removable drive.

Solid arrows: recorded actions or relationships. Dashed arrows: inferred connections.

This collection predates the later external access to Barry’s mailbox.

**A compromised mailbox precedes widespread ransomware**
Internal phishing reaches Robin’s laptop, while administrator logins connect additional systems and precede ransom notes on 306 hosts.

Solid arrows: recorded actions or relationships. Dashed arrows: inferred connections.

Valerie’s recorded credential dump occurs after the earlier domain-controller login; it cannot explain that access.

**Jane’s separate FTP operation**
Jane’s correspondence and encoded commands describe cryptocurrency-data collection, while network flows independently record repeated FTP traffic.

The network flows confirm traffic, not the contents of the transferred files.

## How we investigated it

Barry’s angry messages explained the complaint about him, but we checked his computer to find out what he had done. The employee directory gave us his hostname and IP. File records identified the sensitive material; process records showed archive creation, an upload command, and copies to SchmellyDrive.

The ransomware required a separate investigation. We counted computers with the ransom note, then inspected the first one in the timeline. It held 50 files with the .umadbro extension. Nearby commands refreshed policy, retrieved a payload, and invoked encryption. Decoding the download instruction gave us a domain to search elsewhere.

Eight hosts had run the same discovery command. Two internal IPs had authenticated to all eight; one belonged to a system administrator. Searching that IP’s other logins led to the domain controller and the account lihenry_domain_admin.

That account had also logged into Valerie Orozco’s laptop. Valerie had received a phishing message, but we found no matching click. Local-administrator logins from Robin Kirby’s compromised machine offered another route to investigate. The recorded credential dump on Valerie’s laptop came after the domain-controller login, so that particular command could not explain the earlier access.

For Jane’s activity, we started with network volume. Grouping transferred bytes by destination identified one external address. Traffic to it spanned 27 days, all from Jane’s IP. The destination used port 21, and Jane’s email named the same FTP server.

Her encoded commands described cryptocurrency collection and a daily transfer from ToTheMoon. We decoded them as text and compared the instructions with the network flows.

We kept Barry’s original collection separate from the later mailbox compromise. That let us investigate the ransomware entry point without attributing the attacker’s messages to Barry. Jane’s FTP traffic formed a third timeline.
