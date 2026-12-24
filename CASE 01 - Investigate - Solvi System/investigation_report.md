# Case summary

## What happened

Someone seeking information about Solvi Systems’ DOCKS industrial-control software probed the company’s website and sent employees industry-themed phishing emails. The web attacks returned 404 responses. The email campaign reached 47 employees.

Sales representative Carla Wharton followed a link to an energy-industry document. Soon after it reached her laptop, ecobug.exe appeared and ran. Her computer then connected to an external address at the same time each day. Commands on the machine inspected the environment and attempted to create an administrator account.

On three other computers, the intruder pursued DOCKS and software-development documents. Alexei Petrov’s machine copied material from network shares, compressed it into CollectedData.zip, and invoked an upload. Compromised accounts also requested internal documentation and asked coworkers where to find it.

The case raises the possibility of a future supply-chain attack. The activity we could trace reached the collection of development information; it did not show a malicious update being distributed.

**Industry lures lead to development-document collection**
Phishing reaches employee computers, while separate website probes and later document-collection commands reveal interest in DOCKS.

Solid arrows: recorded actions or relationships. Dashed arrows: inferred connections.

Phishing began before the failed web attacks. No malicious software update or customer compromise is demonstrated.

## How we investigated it

The first alert pointed to a web request containing an attempted script. We searched its user-agent string to find related requests from other IPs, including reconnaissance about DOCKS and Solvi’s partners.

Historical DNS records linked those addresses to three domains. Searching for the domains in email links uncovered 56 messages. This was the useful pivot: the failed web requests supplied infrastructure we could use to investigate a different route into the company. The phishing had begun before the web attacks, so it was not simply a fallback after their failure.

Carla’s directory entry connected her mailbox to her device IP and hostname. That let us follow the email link to a browsing event, the saved document, and the executable. Network-flow records showed 24 connections across 24 days, each at 17:38:25 UTC. We could use that recurring behavior to look for related activity on other hosts.

Comparing the hosts also revealed differences. Three machines had additional commands concerning network shares. On Alexei’s machine, the following commands copied DOCKS documentation, created an archive, and attempted to upload it.

Internal-portal requests and emails from the compromised accounts showed the same interest in development documents. Following that objective helped us understand why the intruder kept searching after gaining access: the employees’ machines were a route to knowledge about the software Solvi built.

Based on SolviSystems prompts and live case telemetry, independently reviewed December 7, 2026. Events are May 2024, UTC. Open Solvi Systems.

## Notes on the maps

**Industry lures lead to development-document collection**
likely operates the delivery domains — DNS and repeated user-agent associations connect infrastructure, not a proven common operator.
