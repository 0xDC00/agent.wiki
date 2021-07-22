## What is Agent?

Agent is a small tool that works based on Javascript.  
This is a personal tool I used mainly for reverse engineering.  
Yes, this isn't a text hooker, but it's good for text hooking. 

## Why Agent?
Other text hookers don't work properly with Emulators.  
Using Agent, you can easily hook text from any Emulators. 

## How it works?
- GUI injects javascript and runtime into the user-determined process.
- The script executes what it's programmed to do.

## Limitation:
As you've already known, Agent works based on a provided script file,  
which means it can do anything you wanted.  
Ie. If Agent doesn't support H-Code, you can write a script that loads H-Code.  
Or you can write a specific script to support custom encoding of the MAGES engine. 

## Demo:
Agent comes with _ExecutionWatch.js (attached with Agent).  
This script would need a code called D-Code to function.  
D-Code works similar to H-Code, but instead of using a fixed address like H-Code,  
D-Code uses a pattern to scan and find the right address to sethook.  
This method can solve the dynamic recompiler of emulators (D-Code could also work with PC Games.) 

Agent + DeepL + Yuzu:\
[![Tantei Bokumetsu](https://img.youtube.com/vi/AkCFYtZe2tM/1.jpg)](https://youtu.be/AkCFYtZe2tM?list=PLTZXVVG9AT6TATy_7ey3jUkE0g35t3xtk)

​Wiki:​ [Finding D-CODE](https://github.com/0xDC00/agent/wiki/Finding-D-CODE)

- Share your game's D-Code with the community: [https://docs.google.com/spreadsheets/d/14k5TBc2cAed8Fcx2fb5schlPh6Ah24dmW3dJpxvNAbc/](https://docs.google.com/spreadsheets/d/14k5TBc2cAed8Fcx2fb5schlPh6Ah24dmW3dJpxvNAbc/) 

P/S: There are only a few D-Codes now, please take a look at the wiki  
to try finding the D-Code for your game and share it with the community.  

Please also share this tool so others could know about it and share their D-Codes as well.  
With everyone's help, we can build a library of D-Code to support all games in no time.

If you have any questions, suggestions or new ideas, please don't hesitate to open an issue.  
Thanks for reading!