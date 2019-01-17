# Welcome to the basic-ai wiki!

You may be wondering why I am doing this.

Easy: to prove that "AI" isn't that hard to make

## How it works:

### L2N Module
This converts the text to a number. Organized by most commonly used chars first. This also allows the M2M module to function.

L2N stands for "Letter to Number"

### M2M module
This allows the "AI" to link an input (from L2N) to an output

M2M stands for "Message to Message"

### AntiBreak module
This is broken down into two things: 

[1] No "Θ", because that can break a string

[2] 25CharLim, limits the string to 25 chars (because Disp doesn't word wrap)