To start your investigation, you will need access to the company's pool of data!

```kql
Employees
| take 10
```

![alt text](image.png)

It shows 10 rows from Employees Table in a database.

---

**Q: How many employees work at Solvi Systems?**

```kql
Employees
| count // 500 Employees
```

![alt text](image-1.png)

We can use the where operator with the Employees table to find a specific employee.

---

**Q: What is the CTO's name?**

```kql
Employees
| where role == "CTO"
| project name , email_addr;
```

```json
{
"name": "Alexis Khoza",
"email_addr": "alexis_khoza@solvisystems.com"
}
```

We can learn more about Alexis Khoza using information from other tables. Let's take her email address from the Employees table and use it in a query for the Email table.

---

**Q: How many emails did Alexis Khoza receive?**

```kql
let ctoEmailRecipient = Employees
| where role == "CTO"
| project email_addr;
Email
| where recipient in (ctoEmailRecipient)
| count //31
```

---

**Q: How many distinct senders were seen in the email logs from eskom.co.za?**

distinct is used to get unique values

```kql
Email
| where sender contains "eskom"
| distinct sender
| count // 745
```

---

**Q: How many distinct websites did “Alexis Khoza” visit?**

```kql
let ctoIP = Employees
| where name contains "Alexis Khoza"
| project ip_addr;
OutboundNetworkEvents
| where src_ip in (ctoIP)
| project src_ip, url
| distinct url
| count // 72
```

![alt text](image-2.png)

---

**Q: How many distinct domains in the PassiveDns records contain the word “real”?**

```kql
PassiveDns
| where domain contains "real"
| distinct domain
| count // 19
```

![alt text](image-3.png)

---

**Q: What IPs did the domain “bit.ly” resolve to (enter any one of them)?**

```kql
PassiveDns
| where domain contains "bit.ly" //30.99.71.8
```

---

**Q: How many distinct URLs did employees with the first name "Mary" Visit?**

```kql
let maryIp = Employees
| where name contains "mary"
| project ip_addr;
OutboundNetworkEvents
| where src_ip in (maryIp)
| distinct url
| count // 847
```

---

**Q: How many authentication attempts did we see to the accounts of employees with the first name Mary?**

```kql
let maryUsername = Employees
| where name contains "mary"
| project username;
AuthenticationEvents
| where username in (maryUsername)
| count // 1150
```
