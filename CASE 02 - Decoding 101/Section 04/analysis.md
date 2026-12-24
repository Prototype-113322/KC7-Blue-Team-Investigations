This section is a bonus, to have a little bit of fun. We're going to look at CTF style cipher challenges and how to tackle them.

Here's the first challenge:

```
EEEEEEEEEeeEeEeEEEEEEEEEEeeEeEEeEEEEEEEEEeeEEEeEEEEEEEEEEeeEEEeEEEEEEEEEEeeEEEEe EEEEEEEEEeeEeeEEEEEEEEEEEeeEeeeeEEEEEEEEEeeeEeeEEEEEEEEEEeeEEeEeEEEEEEEEEeeeEEee EEEEEEEEEeeeEeEEEEEEEEEEEeeEEEEeEEEEEEEEEeeEeeEEEEEEEEEEEeeEeEeeEEEEEEEEEeeEeEEeEEEEEEEEEeeEeeeEEEEEEEEEEeeEEeee EEEEEEEEEeeeEeEEEEEEEEEEEeeEeeee EEEEEEEEEeeEEeEEEEEEEEEEEeeEeeeeEEEEEEEEEeeEeeEEEEEEEEEEEeeeEEEEEEEEEEEEEeeEeEEEEEEEEEEEEeeEeEEeEEEEEEEEEeeEeeeEEEEEEEEEEeeeEEee
```

ou can feed it into CyberChef, and as you can see, the wand appears, meaning it's detected it. But refrain from clicking on it for a second, as there is another thing you should know about CyberChef: it has a Magic operation. Sometimes, even when the wand doesn't work, you can try using Magic to try and find what the possibilities are. Be aware it does not always work.

Try it here.

---

**Q: What is the name of the recipe recommended by the Magic operation, as seen in its table of results?**

**Answer:** Cetacean_Cipher_Decode()

**Answer:** jibba loves talking to dolphins

Sometimes, no magic in the world will help CyberChef find how the string has been encrypted.

That's where dcode.fr comes in handy, as they offer a cipher identifier. Note that it's not always accurate either, and the results are to be taken with a grain of salt. Sometimes it's bang on, other times absolutely not, or it can help you point you in the right direction. Note that dcode.fr also offers explanations about all the encodings/ciphers they handle.

Let's try the following message:

55 33 555 555 2 6 444 8 999 0 9 777 666 8 33 0 7777 6 7777 0 8 44 444 7777 0 9 2 999 0 666 66 222 33 0 88 7 666 66 0 2 0 8 444 6 33 0 3 666 66 8 0 6 33 66 8 444 666 66 0 444 8 0 8 666 0 8 44 33 6

If you try some CyberChef magic, you'll come back empty handed. Try feeding it into dcode.fr's cipher identifier. You should get 18 potential ciphers. The green bar is supposed to represent the likelihood of the encoding/cipher being the right one. In this case, it is pretty accurate.

Remember, this is the type of challenge you might find in a CTF, and research is often needed. If a top result doesn't produce a readable outcome, don't hesitate to explore the other proposed solutions, see what they are, what they look like.

---

**Q: What's the message?**

**Answer:** KELLAMITY WROTE SMS THIS WAY ONCE UPON A TIME DONT MENTION IT TO THEM

Here's another challenge that is more visual, but that technically could also be done with sound:

-- --- .-. ... . / .. ... / .- .-.. ... --- / - .... . / ..-. .-. . -. -.-. .... / .-- --- .-. -.. / ..-. --- .-. / .-- .- .-.. .-. ..- ...

Note that the / are word separators, they might throw off some identifiers, like CyberChef's.

---

**Q: What piece of useless knowledge is hidden there?**

**Answer:** morse is also the French word for walrus

![alt text](image.png)

One last cipher for the road. Try to figure it out on your own using the tools you acquainted yourself with in the previous questions.

Just a note: sometimes ciphers don't carry the formatting (spacing, punctuations…) of the original message. It's up to you to recreate them.

```
AAAAA BAAAB AABBB AAAAA ABABB AABAA BABBA ABBAB BAABB AAABA AAAAA ABBAA ABBAA ABBAB BAABA AABAA AAAAA BAABA BAABA AABBB ABAAA BAAAB ABBAB ABBAA AABAA AAAAA ABABA BAAAB ABBAB ABABA ABBAB ABBAB ABAAB BAAAB AAAAB ABAAA ABBAA AAAAA BAAAA BABBA
```

---

**Q: What is the answer, with restored spacing?**

ASHAMEYOUCANNOTEATTHISONEALSOLOOKSBINARY
