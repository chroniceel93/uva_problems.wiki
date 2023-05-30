# 10033 - Interpreter

This problem, unlike many that are proposed by the OnlineJudge platform, is entirely straightforward. Consequently, my original implementation of the solution was anything but.

Originally, it simply did *not* occurr to me that the modulus operator would allow me to treat mathematical operations normally- And further, it did not occur to me that simply decoding each instruction as it came along was no less efficent than making a dedicated data structure to represent the RAM of our simulated machine. I can't even congradulate myself for managing to fit every discrete value into the size of a 32 bit field, because regular integers would have already given me that with so many less steps, as displayed in the PASCAL rewrite.

To make my frankly insane idea work, I would have to define the struct and implement overloads for addition, multiplication, and equality, as well as several helper functions to give it all functionality. In the end, I had a monster that could take integers, split them up by digit, operate on that abstraction, and convert that back into an integer. For *some reason*.

I literally had to re-invent base-10 multiplication and addition carry-overs, because of this. I am *still* frustrated at myself for committing to such a boneheaded design. I suppose I was rearing for the challenge. I certainly got one. 

Ignoring all of that, the program- *Both* versions of the program, are structured identically. We read the first line of the input, and store that- Eat the following blank line, and then go into our case loop- Where we reset the simulated computer, and iterate down the counter keeping track of how many cases we have left to process.

Each loop, we re-populate the RAM with the inputted data, and re-start the virutal machine- The execution loop runs until it reaches a halt, counting how many ticks pass, before returnig, and outputting that value. The actual execution loop's just a switch statement. That's it- The instruction's decoded, and it's fed into a switch statement. Switch determines what operation's done. It just works, assuming you implement the instructions correctly.

All in all, it was quite enjoyable to throw together. Relaxing.