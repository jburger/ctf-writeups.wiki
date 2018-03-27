# Crikey Con 2018 CTF
## Points: 300
### [URL](https://crikeyconctf.dook.biz/challenges#Security%20Through%20Obscurity!)
#### Last updated March 25 2018
```
GENERIC SPOILER ALERT IS GENERIC!!! 
```

This challenge involved a .NET console application that asks the user for a password, and rejects them if it is incorrect.

A timer counts down if you get it wrong, probably to signal to the competitor that we don't want to try brute forcing this one.

### Tools
To beat this one you'll need: 

- A windows environment
- A .NET decompiler like [dotpeek](https://www.jetbrains.com/decompiler/)
- Something to run snippets of .NET code, like VS Community Edition or my fave: [Linqpad](http://www.linqpad.net/)

### Approach

This one is designed to look a lot harder than it is: it is similar to hacker101: binary, in that it contains a function that spits out the flag for you. The trick here is finding a way to call it - or reverse it.

1. Open the binary in dotpeek and observe that the Program.cs calls a static method on a class called Crypto
2. The function call that determines if the entered password is correct is passed a string that is decoded using a fixed salt, meaning that we could potentially reverse the process to spit out the flag.

#### The fast, 'get me those points' way

Because this assembly has not been obsfuctated, we can just pinch the function from the Crypto class and pull it into Linqpad and execute it. Job done.

#### The slow, 'lets pick apart the algorithm' way

TODO


