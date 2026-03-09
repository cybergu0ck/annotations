# Debugging

<br>
<br>
<br>

## Chapter 1, Introduction

- The objective is to find out what's wrong with stuff, "quick".
- These are universal techniques that will help figuring out any problem on any machine in any language using whatever tools.
- These won't prevent, certify or triage anything.

<br>
<br>

### Debugging vs troubleshooting

- Troubleshooting usually means figuring out what's broken in a particular copy of a product when the product's design is known to be good.
- Debugging usually means figuring out why a design doesn't work as planned.

- Troubleshooting is the process of finding where the smoke is coming from, while debugging is the process of fixing the faulty wire that caused the fire.
- "Doctors troubleshoot the human body—they never got a chance to debug it. It took God one day to design, prototype, and release that product; talk about schedule pressure! I guess we can forgive priority−two bugs like bunions and male pattern baldness."

<br>
<br>
<br>

## Chapter 2, The rules

1. UNDERSTAND THE SYSTEM
1. MAKE IT FAIL
1. QUIT THINKING AND LOOK
1. DIVIDE AND CONQUER
1. CHANGE ONE THING AT A TIME
1. KEEP AN AUDIT TRAIL
1. CHECK THE P LUG
1. GET A FRESH VIEW
1. IF YOU DIDN'T FIX IT, IT AIN'T FIXED

<br>
<br>
<br>

## Chapter 3, Understand the system

- Common sense is to read the instructions, when all else fails.
- If there's a part of a system that is not understood, that is where the problem lies most likely.
- If it is not understood when designing, then it is more likely to be messed up.
- Understanding the system doesn't mean understanding the problem.
  - Nobody understands the problem fully when they see one.
  - Understanding how things are supposed to work will help figure out why they don't.

<br>
<br>

### Read the manual

Understanding the system in essence is to "Read the manual".

- "If you're an engineer debugging something your company made, you need to read your internal
  manual. What did your engineers design it to do? Read the functional specification. Read any
  design specs; study schematics, timing diagrams, and state machines. Study their code, and read
  the comments. (Ha! Ha! Read the comments! Get it?) Do design reviews. Figure out what the
  engineers who built it expected it to do, besides make them rich enough to buy a Beemer."

<br>
<br>

### Read everything in depth

Application notes and implementation guides provide a wealth of information, not only about how something works, but specifically about problems people have had with it before.

<br>
<br>

### Know the fundamentals

It is crucial to have atleast know a little bit about the fundamentals of the technical field.

- If it is not possible to be learnt, follow debugging Rule 8 and Get a Fresh View from someone with more expertise or experience.

<br>
<br>

### Know the roadmap

Know what each module or program is supposed to do with what it receives and transmits through those interfaces.

- When there are parts of the system that are "black boxes," meaning that their internal components are unknown, understanding how they are supposed to interact with other parts allows for locating the problem as either inside or outside the box. If the problem is inside the box, the box must be replaced; if it's outside, a fix is possible.

- A cool example : Suppose you're driving your car and you hear a "tap−tap−tap" sound that seems to go faster as you drive faster. There could be a rock in the tire tread (easy to fix), or maybe something is wrong in the engine (hard to fix); at highway speeds, the engine and the tires speed up and slow down together. But if you understand that the engine is connected to the tires through the transmission, you know that if you downshift, the engine will go faster for the same tire speed. So you downshift, and when the sound stays the same, you figure the problem is in the tire, pull over, and find the rock in the tread. Except for the transmission job you'll need because you downshifted at highway speeds, you've saved yourself an expensive trip to the repair shop.

<br>
<br>

### Know the tools

Many tools have very powerful features that only a well−versed user knows about.

- The more well versed, the easier it will be to see what's going on in the system.
- Know the limitations of the tools.
- Tools can be programming langauages, version control, softwares etc.

<br>
<br>

### Look it up

Don't guess. Look it up.

- If you make guesses when you go to look at a signal on a chip, you may end up looking at the wrong signal, which may look right. If you assume that the parameters to a function call are in the right order, you may skip past the problem just like the original designer did. You may get confusing information or, even worse, falsely reassuring information. Don't waste your debugging time looking at the wrong stuff.
