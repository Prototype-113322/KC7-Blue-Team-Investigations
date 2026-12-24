# Valdoria Votes: testing a claim of hacked ballots

## What happened

A group claimed to have hacked Valdoria’s voting machines. They had compromised election staff accounts and tried to learn how the machines worked, but the investigation found no evidence that they changed votes.

Temporary election staff lead Anderson Snooper visited a lookalike login page. Five hours later, an external IP successfully logged into his account. The intruder used it to ask Snooper’s supervisor how to access voting machines, then searched for an internal AI system and questioned its chatbot.

A separate helpdesk impersonation obtained a password reset for Election Commissioner Arrack Bobama. His account contacted the machine vendor and received a technical guide. Both the vendor and chatbot described machines requiring physical access. In the case’s ending, the attackers used their collected material to make an intimidating video after failing to alter the votes.

**Two account breaches pursue voting-machine information**
A lookalike page and helpdesk impersonation expose staff accounts used to question a supervisor, chatbot and machine vendor.

Solid arrows: recorded actions or relationships. Dashed arrows: inferred connections or explicitly labeled scenario outcomes.

The account breaches establish access to office information; no collected event establishes access to a voting machine or a changed vote.

## How we investigated it

The group’s poster included 55.49.227.170, but that address had no hits in inbound traffic. Historical DNS linked it to valdoriavotesgov.com, a lookalike of valdoriavotes.gov. Searching the domain’s other IPs found 26 requests about new hires, voting-machine specifications, and a technical manual.

Snooper’s browsing history showed a visit to the fake login page on October 7. Two seconds later, a request included his username and a masked password field. Five hours after the visit, a related external IP logged into his account. The login gave us a reason to examine what happened inside the account.

Messages to Snooper’s supervisor mentioned an internal AI system. Requests from Snooper’s device then tried several subdomains, receiving 404 errors until elections-chatbot returned 200. We matched its conversation identifier to AIPrompts and read what the intruder asked about voting-machine access.

Bobama’s helpdesk transcript explained the other account takeover. The caller failed identity verification, then used urgency and authority to persuade the helpdesk to reset the password. A successful login from known infrastructure followed. His vendor correspondence included a network guide and said the machines required physical access, corroborating the chatbot’s answer.

The two account breaches explained how the attackers obtained convincing material for their video. They did not substantiate its central claim. The investigation had to assess access to office accounts and access to voting machines separately.
