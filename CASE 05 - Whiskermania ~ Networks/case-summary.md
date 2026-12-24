CASE SUMMARY: Payment Shadow Campaign

You've uncovered what Jamie couldn't finish investigating:

Attack Summary:

Initial Access: Phishing via whiskersandwonders-hr.com
Targets: 3 employees with donation system access
C2 Domain: update-cdn-service.xyz
C2 IP: 185.174.137.42
Port: 443 (HTTPS, blending with normal traffic)
Duration: ~4 days active
Indicators of Compromise:

DNS: update-cdn-service.xyz
IP: 185.174.137.42
Proxy: /api/v1/status, /api/v1/config patterns
Recommended Actions:

Block C2 domain at DNS
Block C2 IP at firewall
Block URL patterns at proxy
Isolate compromised hosts
Reset credentials for affected users
Morgan stares at the screen. "We need to tell someone. The board. Maybe law enforcement."

"Definitely," you say.

"And Jamie…" Morgan pauses. "Should we tell Jamie what you found?"

You look at the post-it notes. The cold coffee. Biscuits, still asleep on the desk, completely unbothered by the crisis you just uncovered.

"I think Jamie already knows. That's why they left us the breadcrumbs."
