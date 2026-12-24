Let's put into practice all you've learned so far by solving some challenges!

36 38 20 31 31 31 20 31 31 37 20 39 38 20 31 30 38 20 31 30 31 20 33 32 20 31 30 31 20 31 31 30 20 39 39 20 31 31 31 20 31 30 30 20 31 30 35 20 31 31 30 20 31 30 33 20 33 32 20 31 30 30 20 31 31 31 20 31 31 30 20 33 39 20 31 31 36 20 33 32 20 31 31 35 20 39 39 20 39 37 20 31 31 34 20 31 30 31 20 33 32 20 31 30 39 20 31 30 31 20 34 36

---

**Q: First, can you recognise this encoding?**

**Answer:** HEX

---

**Q: What did the previous string decode to?**

From Hex ---> From charcode(Base 10)

**Answer:** Double encoding don't scare me.

MDEwMDExMTAgMDExMDExMTEgMDExMTAxMDAgMDAxMDAwMDAgMDExMDAxMDEgMDExMTAxMTAgMDExMDAxMDEgMDExMDExMTAgMDAxMDAwMDAgMDExMTAxMTEgMDExMDEwMDAgMDExMDAxMDEgMDExMDExMTAgMDAxMDAwMDAgMDExMTEwMDEgMDExMDExMTEgMDExMTAxMDEgMDAxMDAwMDAgMDExMTAxMDAgMDExMDEwMDAgMDExMTAwMTAgMDExMDExMTEgMDExMTAxMTEgMDAxMDAwMDAgMDEwMDAwMTAgMDAxMTAxMTAgMDAxMTAxMDAgMDAxMDAwMDAgMDExMDEwMDEgMDExMDExMTAgMDAxMDAwMDAgMDExMTAxMDAgMDExMDEwMDAgMDExMDAxMDEgMDAxMDAwMDAgMDExMDExMDEgMDExMDEwMDEgMDExMTEwMDAgMDAxMDAwMDE=

---

**Q: What about this one?**

From Base64 --> From Binary

**Answer:** Not even when you throw B64 in the mix!

---

**Q: The previous string looked very repetitive before decoding, didn't it?**

You're good! Let's ramp it up 😈 The magic wand won't save you now!

```
3d 3d 77 50 6c 31 47 49 79 39 6d 5a 67 49 58 5a 6b 4a 58 59 6f 42 79 5a 75 6c 47 61 30 56 57 62 76 4e 48 49 6c 5a 58 59 6f 42 53 64 76 6c 48 49 30 64 69 62 76 52 45 49 2f 55 47 62 77 6c 6d 63 30 42 53 51
```

---

**Q: Can you manage to decode that one?**

From Hex --> Reverse --> From Base 64
// A triple? Don't you have something harder for me?

![alt text](image.png)

48 49 49 49 48 49 48 48 32 49 48 48 48 49 49 49 48 32 48 49 48 48 49 49 49 48 32 49 48 49 48 48 49 49 48 32 48 49 49 49 48 49 49 48 32 48 48 48 48 49 49 49 48 32 48 49 49 48 48 49 49 48 32 48 48 48 48 48 49 48 48 32 49 49 49 48 48 49 49 48 32 49 49 49 48 48 49 48 48 32 49 48 48 48 48 49 49 48 32 48 49 49 48 49 49 49 48 32 48 49 49 49 48 49 49 48 32 48 48 48 48 48 49 48 48 32 48 49 49 48 49 48 49 48 32 48 48 48 48 48 49 48 48 32 48 48 49 49 48 49 48 48 32 49 49 49 48 48 49 49 48 32 49 48 48 48 48 49 49 48 32 48 49 49 49 48 49 49 48 32 48 49 48 49 48 49 49 48 32 48 48 48 48 48 49 48 48 32 48 48 48 49 48 49 49 48 32 48 49 48 48 48 49 49 48 32 48 48 49 49 48 49 49 48 32 48 48 48 48 48 49 48 48 32 48 49 49 48 48 49 49 48 32 48 49 49 49 48 49 49 48 32 48 48 48 48 48 49 48 48 32 48 49 49 48 48 49 49 48 32 49 49 48 48 48 49 49 48 32 48 49 48 48 49 49 49 48 32 49 49 49 48 48 49 49 48 32 48 49 49 48 48 49 49 48 32 48 48 48 48 48 49 48 48 32 48 48 49 49 48 49 49 48 32 49 48 48 48 48 49 49 48 32 48 49 49 49 48 49 49 48 32 48 49 48 49 49 49 49 48 32 48 48 48 48 48 49 48 48 32 48 49 49 48 48 49 49 48 32 48 49 49 49 48 49 49 48 32 48 48 48 48 48 49 48 48 32 49 48 48 48 49 49 49 48 32 49 48 48 48 49 49 49 48 32 48 49 49 49 48 49 49 48 32 48 48 48 48 48 49 48 48 32 49 48 48 48 48 49 49 48 32 48 49 49 49 48 49 49 48 32 48 48 48 48 49 49 49 48 32 48 48 48 48 48 49 48 48 32 48 48 48 49 48 49 49 48 32 48 49 48 48 48 49 49 48 32 48 48 49 49 48 48 49 48

---

**Q: That one is a bit trickier, no?**

**Answer:** You can add as many steps as you want, I ain't scared.

1. From Decimal (converts decimal ASCII codes into binary digits)
2. From Binary
3. Reverse (reverse the output)
4. ROT13

---

**Q: We found this script on a compromised machine. Can you make sense of it?**

```powershell
#Obfuscated payload
$key = 0x8F
$payload = "jbe+q/6+m3+ru/K/uj/rqHO4vyv5nv/r8zv66j+rG/65uru9"

# Decode

$s1 = -join ($payload.ToCharArray()[-1..-($payload.Length)])
$s2 = [System.Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($s1))
$msg = -join ($s2.ToCharArray() | ForEach-Object { [char]([byte][char]$\_ -bxor $key) })

# Execute

Write-Host $msg

# Cleanup traces

Remove-Item $MyInvocation.MyCommand.Path -Force -ErrorAction SilentlyContinue
```

This might look daunting, but a script is just a recipe when you really think about it. It also has ingredients ($variables for example), steps to follow, and a final result once its done cooking/running.

⚠️ DO NOT RUN THIS SCRIPT ⚠️

Just decode its payload with CyberChef.

**Answer:** yeah I guess this one was a bit evil

![alt text](image-1.png)
