# Memory

`Images work best with dark-mode`

So I wanted to design a **memory cell**, but I didn't just wanted to use something I learned as a "shape" - of course I knew about flip-flops but I wanted to design mine from ground-up. So instead I used what I knew about transistors.

So I set one of them up in a simple configuration just like this:

![image-alt](./img/simple-transistor-circuit.svg)

Now when I press the SW, the LED diode (D) lights up, right? That's how a transistor works. 

There is a trick with relays - I like to use a lot, when you connect a paralell power line from the C to one of the NO contact(s) - back to the coil - the relay can "hold itself" right after It's been powered up once. 

![image-alt](./img/relay-hold-circuit.svg)

Now I wonder if I can do the same with a transistor. 
Since transistors are not dry-contact machines. They don't have NO / NC terminals, but they have different properties that I can **exploit** to establish the same logic.

So I want to make a LED turn on - and held turned on until I break the contact forcefully (RESET).

For this I use an NPN transistor (look at the previous design) and I know that on the collector side - when the current is flowing (the transistor is turned on) the voltage is **zero** - as there should not be any potential difference (closed loop).

Now if I drive the base of a second NPN transistor from the collector - I got an inverted behavior. When the first transistor is turned on, the voltage at the second transistor's base should be 0 (the second transistor stays off) - and when the first transistor is off, the voltage at the second transistor's base should rise to VCC (as the first transistor's loop is open, the difference between collector and emitter (GND) should be around the VCC rail). 

Now I have a signal and the inversion of that signal on the two transistors. Now from the second transistor's collector, I draw a line to the base of the first transistor (and putting some resistance) - so what happens now? 

When the first transistor turns on, the second turns off. When the second turns off, the voltage at it's collector rises to VCC - driving it back to the first transistor's base - which keeps the first transistor on - and that keeps the second off. So this circuit has a memory now. 

![image-alt](./img/flip-flop-simple.svg)


Now when I press the switch, D1 stucks turned on, until I disconnect the (Rf) resistor's feedback loop. And this means now we have a **SET point** (the switch) and the **RESET point** (the Rf resistor's loop)

Now if I swap the switch with another transistor and I integrate a transistor by the Rf resistor, I can **digitally control** setting and reseting the memory cell. I can read the value from D1 (output) or D2 (!output).


As a next step I have to figure out how can I access each memory cell in a multiplexed way. So I order them in rows and columns. The columns should be 8 cell wide and there should be as many rows as I can fit on my PCB. 

I call the columns **bit select** and the rows **byte select** now to select any memory cell, I have to power one bit select line and one byte select line - so I can address each to SET them. 

![image-alt](./img/memory-grid.svg)

Now I have to come up with two grids, `SET GRID` and `RESET GRID` where each intersection has to be an `and gate` constructed from 2 transistors. When both of the transistors are activated, it drains or sets the **flip-flop** digitally.

So I came up with the following design:

![image-alt](./img/my-memory-cell-design.svg)

This encorporates the **set** and **reset** grid selector gates and the flip-flop inbetween.