### First, a primer on CyberChef.

### It's called " the Cyber Swiss Army Knife" because it offers a wide range of capabilities. It might seem a bit overwhelming at first, and some options you might never use yourself.

### Here is a look at the interface:

### screenshot of the CyberChef interface with numbers from 1 to 5 for each section, explained below

### On the left-hand side, you have the menu. They're all categories of "operations" to perform. If you click on any of them, it will expand with all the options in that category. Note that the category Favourites contains the default most used operations, and you can edit it as you see fit.

### The search bar, just above the menu, to find the operation you want more quickly. If you know what it is called.

### In the middle is the "recipe" panel. A recipe is one or more operations you want to perform on the data. You can see at the bottom that performing the operation is to "bake." A chef indeed 🧑‍🍳

### The top-right panel is where you will write/paste the data you want transformed. The "ingredients", if you will.

### The bottom-right panel will show the result of the recipe once it's done baking. The cake I guess 🧁

### Each operation has an explanation attached to it and most of them also contain a link to the related wikipedia article. Try it yourself: click on the Favourites menu, then hover over the operations.

![alt text](image.png)

**Which symbol is used as an example in the "Url Decode" operation?**

= (Symbol)

## the binary format 🤖

### Binary is the most basic computer language, made up of 1 and 0 only. It is very easy to recognise.

### Every character and number and symbol you can see on your keyboard (or not) has a binary representation. You can easily find conversion tables online.

### But let's get back to CyberChef.

In the search field, type "binary" to get all the relevant results.

### You would use to binary to convert a sentence into binary. Try it. You can either double-click on the operation or drag it into the recipe field. Then in the input field, type your name. CyberChef is by default set to "autobake" and the result will appear in the bottom panel without you having to click on bake.

01100010 01100101 01100101 01110000 00100000 01100010 01101111 01101111 01110000 00100000 01110100 01101000 01101001 01110011 00100000 01101001 01110011 00100000 01100010 01101001 01101110 01100001 01110010 01111001 00101110

## What does this binary string say?

// beep boop this is binary.

![alt text](image-1.png)

### The decimal data format is a shorter representation of the binary format. The number is a result of the addition of the 1s in the binary. It is between 1 and 3 digits long.

### Let's do a very short intro to binary math with 4-bits examples. Binary is read from right to left, where the rightmost position = 1, and every position after is doubled.

0 0 0 0 // binary
8 4 2 1 // position

### To figure out the number it represents, you need to add the "positions" together.

// This example = 1
0 0 0 1 // only the first position is toggled "on"
8 4 2 1 // therefore only 1 counts

// This example = 5
0 1 0 1 // the first and third positions are toggled "on"
8 4 2 1 // 1 + 4 = 5

// This example = 15
1 1 1 1 // all positions are toggled "on"
8 4 2 1 // 1 + 2 + 4 + 8 = 15

### Remember that the binary format uses a full byte, or 8 bits, which is double the length of our examples here. But it works the same, and the 1, 5 and 15 we got here could be decimal data. If you want to have fun, you could try doing the math with the first letter of your name, since you checked out its binary format in the previous question, and then verify you got it right by doing To Decimal in CyberChef on that letter.

### Otherwise, use From Decimal and check out the following message:

73 32 104 97 116 101 32 109 97 116 104 115 32 232 45 233

## What does the decimal encoded string says?

00110111 00110011 00100000 00110011 00110010 00100000 00110001 00110000 00110100 00100000 00111001 00110111 00100000 00110001 00110001 00110110 00100000 00110001 00110000 00110001 00100000 00110011 00110010 00100000 00110001 00110000 00111001 00100000 00111001 00110111 00100000 00110001 00110001 00110110 00100000 00110001 00110000 00110100 00100000 00110001 00110001 00110101 00100000 00110011 00110010 00100000 00110010 00110011 00110010 00100000 00110100 00110101 00100000 00110010 00110011 00110011

// I hate maths è-é
![alt text](image-2.png)

### Hexadecimal is another shorter way of representing binary data. And it is easily recognisable because it is made up of the numbers 0-9 and letters A-F.

### If you've ever dabbled in html/css or digital art, you know colours have an hexadecimal code. For example, the orange used by KC7 has the code FF5700.

### For a more relevant cybersecurity example, if you were to look at network traffic using Wireshark, you would see the data represented in hexadecimal (the bottom panel in the picture below).

### Let's link hexadecimal back to binary and decimal. A byte (8 bits) of binary data is represented by only two characters in hex, each one the equivalent of a set of 4 bits. Each half works like decimal would, as in it adds the positions of the 1s together. But because it has to be only one character, hex cannot go beyond 9 (while decimal could), and 10 to 15 are represented by A to F.

### One more math example to make it clearer, but this time with 8 bits:

1 0 1 0 0 0 1 1 // binary
128 64 32 16 8 4 2 1 // decimal: 1 + 2 + 32 + 128 = 163
8 4 2 1 8 4 2 1 // hexa: 8 + 2 = A and 2 + 1 = 3 => A3

### In the search field of CyberChef, type "hex" to get the hexadecimal operations. You can try out To Hex with your name to see what it would look like in hexadecimal.

### Otherwise, put From Hex in the recipe panel, and this string in the input panel:

4f 68 20 6e 6f 21 20 59 6f 75 27 76 65 20 62 65 65 6e 20 68 65 78 65 64 21

## What is the decoded message?

// Oh no! You've been hexed!

![alt text](image-4.png)

### Have you noticed the small wand next to the word "Output" in CyberChef?wand_iconIt means it has detected the encoding, and you don't even need to come up with a recipe yourself!

### You can hover over the wand to see what CyberChef thinks the recipe is and its result. Or you can click on it and the recipe panel will fill with the detected recipe and the decoded message will appear in the output panel.

### Try it with the following secret:

00110101 00110000 00100000 00110111 00110101 00100000 00110111 00110010 00100000 00110110 00110101 00100000 00110010 00110000 00100000 00110110 01100100 00100000 00110110 00110001 00100000 00110110 00110111 00100000 00110110 00111001 00100000 00110110 00110011 00100000 00110010 00110001

## What recipe was used? (give the answer in the same order that CyberChef did, without comma in between)

![alt text](image-5.png)

// From Binary From Hex
