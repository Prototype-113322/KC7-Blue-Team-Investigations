The Valdoria Board of Elections is gearing up for the most critical election in recent memory. To ensure a smooth voting experience, the board has hired additional poll workers in the past month, preparing them to support operations and assist voters. Officials have made it clear that the voting machines are highly secure, working tirelessly to reassure the public about the integrity of the election process.

However, malicious actors are actively working to sow doubt, hoping to make citizens question the validity of their vote. As Election Day approaches, Valdoria's citizens anxiously watch, wondering if democracy will withstand these challenges.

Your mission: investigate the events leading up to this critical election. Analyze the data, uncover any hidden agendas, and help protect the integrity of Valdoria's vote.

Let's Get Familiar with the team at Valdoria Board of Elections.

The Employees table contains information about all the staff who are part of the Valdoria Board of Elections.

We'll use KQL (Kusto Query Language) queries to explore our data. Don’t worry, we’ll provide you with some queries to get started with the game.

---

**Q: 1. What is the name of the Deputy Commissioner?**

```kql
Employees
| where role contains "deputy commissioner"
| distinct name // Hilary Binton
```

---

**Q: 2. What is Dora Thomas' role?**

```kql
Employees
| where name contains "Dora Thomas"
| distinct role // Polling Station Supervisor
```

---

**Q: we know the temporary staff at the Valdoria Board of Elections has a supervisor, but we’re not sure of their exact title—Temp Staff Supervisor? Temp Election Support Supervisor?**

---

**Q: 3. What is this supervisor's name?**

```kql
Employees
| where role has_any ("temp", "Supervisor") // Barry Schmelly
```

---

**Q: 4. What is Barry Schmelly's IP address?**

```kql
Employees
| where name == "Barry Schmelly"
| distinct ip_addr // 10.10.0.12
```

In a security investigation, the count operator is useful for understanding the volume or frequency of certain events, such as how many times a particular IP address has accessed a system, how many failed login attempts occurred, or how many times a specific process has run. This can help you quickly identify suspicious activity, detect patterns, and prioritize areas that may require deeper investigation based on abnormal or high activity levels.

---

**Q: 5. How many emails did Barry Schmelly receive?**

```kql
let BarryEmail = Employees
| where name == "Barry Schmelly"
| distinct email_addr;
Email
| where recipient in (BarryEmail)
| count //37
```

The distinct operator is super useful for filtering out duplicate data so that you're only looking at unique events or values. This can help you focus on key details, like identifying unique IP addresses, user accounts, or processes involved in an incident, without getting overwhelmed by repetitive or redundant entries. It allows you to streamline your analysis and spot patterns or anomalies more effectively.

---

**Q: 6. How many distinct commands were run on Barry Schmelly's machine?**

```kql
let BarryHostname = Employees
| where name == "Barry Schmelly"
| distinct hostname;
ProcessEvents
| where hostname in (BarryHostname)
| distinct process_commandline
| count // 173
```

Sometimes, you’ll want to look at multiple items at once in another table. You can’t be expected to type all of those items by hand, or even to look for them one by one. That’s where let statements can save you time! A let statement allows you to save values in a variable that you can then access easily by calling the variable in your query. Let’s try an example.

What if we wanted to see all the URLs browsed by employees with the name William? To find it we’d need to find all their IP addresses. But there are so many Williams! Instead of typing each one in separately, we can save the IP addresses in a let statement

---

**Q: 7. How many distinct URLs did employees with the first name William visit?**

```kql
let wills_ips =
Employees
| where name has "William"
| distinct ip_addr;
OutboundNetworkEvents
| where src_ip in (wills_ips)
| distinct url // 217
```

---

**Q: 8. How many authentication attempts did we see to the accounts of employees with the first name William?**

```kql
let WilliamUsername = Employees
| where name has "William"
| distinct username;
AuthenticationEvents
| where username in (WilliamUsername)
| count // 183
```
