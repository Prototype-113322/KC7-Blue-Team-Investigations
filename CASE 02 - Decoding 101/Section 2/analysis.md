### Now that you've seen the basic machine data formats, let's dive into more complex formats and other data transformations. Those are often used by threat actors to obfuscate their real intentions. Sometimes even in combination!

While playing KC7, you'll stumble upon such instances, so it's a good thing to be able to recognise them.

### We will start with an easy transformation: reversing a string.

It's like if you were reading the sentence in a mirror.

### In CyberChef, look for the Reverse operation.

## What does rorrim weivraer spell out?

![alt text](image.png)

### A common, but slightly harder transformation is ROT13.

### Imagine all the characters were on a wheel. Then rotate that wheel 13 times, and you'll get the new character.

## For example, KC7cyber would become XP0plore.

### Try it yourself. Search ROT13 on CyberChef and add it to the recipe. Don't get the same result? Notice how there are checkboxes in the recipe? Sometimes, you have to take those specificities into account. Here our string, "KC7cyber", has both capital letters and numbers in it. We also want to rotate them, so you should check those boxes.

### 13 is the default. Which means, you can turn it more or less. When you're not sure how many times the wheel was turned, you can use ROT13 Brute Force. CyberChef will then compute a small number of attempts.

### Try it yourself with this string: Gwc axqv um zqopb zwcvl jijg.

## CyberChef prints out the amount of rotations it did by default. How many times did it do it here?

18 // Amount = 18: You spin me right round baby

![alt text](image-1.png)

### Base64 is just one of the encoding in the Base family, but it is the most widely used.

### It uses 64 characters: A-Z, a-z, 0-9, and + / =.

### You will in fact often recognize it thanks to the = at the end of the encoded strings, though it is only used for padding. Put simply, padding is used when a byte (8 bits) contains empty space, which needs to be filled for the encoding to work.

### Here is what such a string would look like: SSdtIGFsbCBhYm91dCB0aGF0IGJhc2UsICdib3V0IHRoYXQgYmFzZQ==

### Load the From Base64 recipe into CyberChef.

## What is the decoded version of that string?

// I'm all about that base, 'bout that base

![alt text](image-2.png)

### XOR is short for "exclusive or". Basically, it only returns true when both sides are different.

It'll be easier to understand with a small table, and because it's computer stuff, back to 1s and 0s.

0 xor 0 = False
0 xor 1 = True
1 xor 0 = True
1 xor 1 = False

### Yeah. I know.

### To encrypt something with XOR, you need to give it a key. Bring up the XOR operation in CyberChef. You see there are a few options. You can decide the formatting of the key and the Scheme. For the following example, the key is in HEX: BEEF, and the scheme is standard. Complete the following recipe.

## What does it say?

// This is XORcery x.x

![alt text](image-3.png)

### The problem with a XOR encoded string is that you do not necessarily have the key. Sometimes you can find it hardcoded in a script, but sometimes you don't have any other choice than to brute force.

### Thankfully, CyberChef also has a XOR Brute Force operation. For the sake of this exercise, you don't have to change anything in the default recipe.

### Here is the string to brute force: W>}s{>wp>rwu{>>il{}uwpy>|rr0.

### A lot of results appear, it's all the attempts made by CyberChef, with the key tested at the beginning of the line. You'll have to find the result that is a human readable sentence. I made sure you didn't have to scroll too far down, don't worry.

## What is the key used here?

Key = 1e: I came in like a wrecking ball.
![alt text](image-4.png)
