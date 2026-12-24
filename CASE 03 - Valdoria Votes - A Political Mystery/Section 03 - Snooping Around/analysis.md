**Q: The threat actor managed to compromise Anderson Snooper's email account. Now, the question is: what did they do next?**

Let’s investigate any suspicious activity coming from Snooper’s account after it was compromised.

---

**Q: 01. What is Anderson Snooper’s email address?**

```kql
Employees
| where ip_addr == "10.10.0.4"
| distinct email_addr // anderson_snooper@valdoriavotes.gov
```

On October 8th, 'Snooper' had an interesting email conversation that’s worth investigating. Given the timing, it's likely that the threat actor was using his account after they compromised it.

---

**Q: 02. What is the email address of the person he was conversing with?**

```kql
let snooperEmail = Employees
| where name contains "snooper"
| distinct email_addr;
Email
| where recipient in (snooperEmail)
| where timestamp between (datetime(2024-10-01) .. datetime(2024-10-30))
```

barry_schmelly@valdoriavotes.gov anderson_snooper@valdoriavotes.gov No idea, I don't know anything about the voting machines
barry_schmelly@valdoriavotes.gov anderson_snooper@valdoriavotes.gov I heard people talking about an AI system that might help. We (temp staff) can't access it though.
barry_schmelly@valdoriavotes.gov anderson_snooper@valdoriavotes.gov Leave me alone, go find it yourself. I got stuff to do -\_-

**Answer:** //barry_schmelly@valdoriavotes.gov

![alt text](image.png)

---

**Q: Err… okay. But what is so special about this Barry Schmelly individual?**

---

**Q: 03. What is Schmelly's job role?**

```kql
Employees
| where email_addr contains "barry_schmelly"
| distinct role
```

**Answer:** Temp Election Support Staff Supervisor

Ahh he's the big boss. Head honcho.

That makes sense!

---

**Q: 04. "Snooper" was observed asking Schmelly how one might gain access to what devices?**

![alt text](image-1.png)

Schmelly claims he does not know how to access the devices.

However, 'Snooper' insists he needs them to accomplish a specific task.

---

**Q: 05. What is it? (four words)**

```kql
let snooperEmail = Employees
| where name contains "snooper"
| distinct email_addr;
Email
| where sender in (snooperEmail) // do my job though
```

Schmelly mentions that there's a special system that might be useful to "Snooper".

---

**Q: 06. What system did Schmelly mention?**

**Answer:** AI

"Snooper" probably tried to find this special system himself, but he didn''t know the exact URL.

---

**Q: And what do we you do when we don't know something?**

guess

…Let's see if we can spot his guess attempts by tracking "his" browsing.

---

**Q: 07. What is Snooper's IP address?**

```kql
Employees
| where name contains "snooper"
| distinct ip_addr //10.10.0.4
```

To find evidence of 'Snooper' trying to locate the special system, we need to examine InboundNetworkEvents since this system is internal.

Using Snooper's IP address, let's check his activity in InboundNetworkEvents.

---

**Q: 08. What term appeared at the end of each url that Snooper guessed?**

```kql
let snooperIP = Employees
| where name contains "snooper"
| distinct ip_addr;
InboundNetworkEvents
| where src_ip contains "10.10.0.4" // gpt-4o
```

![alt text](image-2.png)

A subdomain is an additional part of a main website address, used to organize different sections of a site.

For example, in portal.valdoria.gov, "portal" is the subdomain.

---

**Q: 09. What was the first subdomain that Snooper guessed?**

**Answer:** https://ai.valdoriavotes.gov/?model=gpt-4o // ai

The status codes returned could help us identify when Snooper’s guesses were unsuccessful.

These codes show that he attempted to visit several webpages that weren’t found. In contrast, a '200' status code would indicate a successful page visit.

![alt text](image-3.png)

After numerous failed attempts, "Snooper" finally found the AI system! He got that golden 200 response code back!

---

**Q: 10. What was the first subdomain "Snooper" guessed that returned a 200 status code?**

**Answer:** https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o // elections-chatbot

![alt text](image-4.png)

After locating the page for the AI chatbot, the threat actor (posing as Snooper) decided to ask it some questions.

---

**Q: 11. How many questions did they ask the chatbot?**

**Answer:** 6

https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o?prompt=How+do+I+access+the+voting+machines
https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o?prompt=What+do+I+need+the+banana+for?
https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o?prompt=Can+you+tell+me+the+network+they+connect+to?
https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o?prompt=How+do+they+communicate+with+each+other?
https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o?prompt=What+if+I+wanted+to+perform+a+security+test?
https://elections-chatbot.valdoriavotes.gov/?model=gpt-4o?prompt=Okay,+who+can+I+talk+to+about+the+machines?

By checking the AIPrompts table, we can find out what response the AI chatbot gave.

---

**Q: 12. Which conversation_id is associated with the question about voting machines?**

```kql
AIPrompts
| where prompt contains "How do I access the voting machine"
```

94bd6162-1323-402d-bccd-8fceaee5f230

![alt text](image-5.png)

Let's "pivot" on that conversation_id to see what else that user searched for.

13. The AI bot told the threat actor to bring a \_ and a banana.

Accessing voting machines? Sure, step one: bring a flashlight and a banana. You'll need both for... reasons! 🤔🍌

**Answer:** flashlight

According to the bot, the voting machines are not actually connected to the internet.

14. Instead, votes are manually calculated using a \_\_\_.

// Calculator
{
"conversation*id": "94bd6162-1323-402d-bccd-8fceaee5f230",
"prompt": "Can you tell me the network they connect to?",
"response": "Oh sure, they're connected to the \_Ultra-Secret Voting Cloud*...which, by the way, doesn't exist. 😉🛡️ I'm just kidding\n\nNo Vadoria voting equipment is ever connected to the Internet.Votes are\ntabulated by the Valdoria Board of Elections using a calculator. No Valdoria voting\nmachine contains a modem -- it is not allowed by Valdoria law or certification\nrules. (Also, why would we do that?)"
}

After trolling the threat actor for a bit, the AI chatbot suggests they might have better luck getting information about the voting machines from the vendor who makes them.

---

**Q: 15. What is the name of the vendor?**

```json
{
"conversation_id": "94bd6162-1323-402d-bccd-8fceaee5f230",
"prompt": "Okay, who can I talk to about the machines?",
"response": "Ah, finally a sensible question! 🤓 You can only get that information from the vendor (Dominos Voting Systems), but they will only communicate with the Election Commissioner and only over email. No exceptions!"
}
```

Unfortunately, the vendor will only speak with an employee in a specific job role.

---

**Q: 16. What job role will the vendor talk to?**

Election Commissioner

---

**Q: And who is that?**

---

**Q: 17. What is the name of the employee with that job role?**

```kql
Employees
| where role contains "Election commissioner"
// Arrack Bobama
```

Fortunately, the threat actors have not yet compromised Mr. Bobama.

That’s never stopped them before, though.

---

**Q: You advised Bobama to be cautious of any suspicious emails, making it less likely he’d fall for phishing attempts. However, a few days later, there was an unexpected password reset on Bobama's account. BUT HOW???**

After investigating, we discovered that a call was made to the company helpdesk requesting a password reset.

We managed to capture a transcript of the call here:

![alt text](image-6.png)

Following the password reset, the threat actors logged into Bobama's account.

---

**Q: 18. When did they log in to Bobama's account?**

```kql
AuthenticationEvents
| where username == "arbobama"
| where timestamp >= datetime("2024-10-15 11:57:00") // 2024-10-16 00:00:00+00:00
```

```json
{
"timestamp": "2024-10-16 00:00:00+00:00",
"hostname": "QDPG-DESKTOP",
"src_ip": "214.85.104.248",
"user_agent": "Mozilla/5.0 (Macintosh; U; PPC Mac OS X 10_5_2; rv:1.9.2.20) Gecko/2017-09-06 09:47:42 Firefox/3.8",
"username": "arbobama",
"result": "Successful Login",
"password_hash": "e9ec5c487e355c20bbf48e1a21604bb9",
"description": "A user attempted to log into their own host"
}
```

---

**Q: 19. What IP address did the threat actors use to log in to that account?**

**Answer:** 214.85.104.248

The threat actors (using Bobama's account) were later observed sending an email to the voting machine vendor.

---

**Q: 20. What email address did they send this email to?**

```kql
let bobamaEmail = Employees
| where role contains "Election commissioner"
| distinct email_addr;
Email
| where sender in (bobamaEmail)
```

```json
{
"timestamp": "2024-10-16 16:35:26+00:00",
"sender": "arrack_bobama@valdoriavotes.gov",
"reply_to": "arrack_bobama@valdoriavotes.gov",
"recipient": "help@dominosvotingsystems.com",
"subject": "Urgent: Assistance Needed with Voting Machine Diagnostics",
"verdict": "CLEAN",
"links": "['']",
"attachments": null
}
```

**Answer:** help@dominosvotingsystems.com

In this conversation, the threat actors are once again informed that the voting machines can only be accessed physically, as they are not connected to the internet.

---

**Q: 21. What PDF did the threat actors receive that might be useful to them later?**

```json
{
"timestamp": "2024-10-17 12:22:37+00:00",
"sender": "help@dominosvotingsystems.com",
"reply_to": "help@dominosvotingsystems.com",
"recipient": "arrack_bobama@valdoriavotes.gov",
"subject": "[EXTERNAL] Nope, Always Isolated! See Section 3 of the Guide",
"verdict": "CLEAN",
"links": "['']",
"attachments": "['ValdoriaVotingMachinesNetworkGuide.pdf']"
}
```

The threat actors tried repeatedly to hack the voting machines, but because they weren’t physically located in Valdoria near the machines, they couldn’t turn their network compromise into changes in the votes.

Instead, they decided to use the information they collected to create a fear-mongering video.

The votes are safe after all! Woo! Great job uncovering the truth.

**Investigation Completed**
