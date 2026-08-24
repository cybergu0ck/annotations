# A philosophy of software design

<br/>
<br/>
<br/>

## Preface

The most fundamental problem in computer science is problem decomposition: how to take a complex problem and divide it up into pieces that can be solved independently.

There is quite a bit of scientific evidence that outstanding performance in many fields is related more to high-quality practice than innate ability (see, for example, Talent is Overrated by Geoff Colvin).

Reading a lot of code exposes oneself to a variety of approaches, both good and bad.

<br/>
<br/>
<br/>

## Chapter 1 - Introduction

Writing computer software is one of the purest creative activities in the history of the human race.

- All programming requires is a creative mind and the ability to organize your thoughts. If you can visualize a system, you can probably implement it in a computer program.
- This means that the greatest limitation in writing software is our ability to understand the systems we are creating.
- Over time, complexity accumulates, and it becomes harder and harder for programmers to keep all of the relevant factors in their minds as they modify the system.
- Complexity increases inevitably over the life of any program.

There are two general approaches to fighting complexity,

1. The first approach is to eliminate complexity by making code simpler and more obvious. For example, complexity can be reduced by eliminating special cases or using identifiers in a consistent fashion.
1. The second approach to complexity is to encapsulate it, so that programmers can work on a system without being exposed to all of its complexity at once. This approach is called modular design. In modular design, a software system is divided up into modules, such as classes in an object-oriented language. The modules are designed to be relatively independent of each other, so that a programmer can work on one module without having to understand the details of other modules.

<br/>
<br/>

### Waterfall

Waterfall model is a software development approach in which a a project is divided into discrete phases such as requirements
definition, design, coding, testing, and maintenance. Each phase completes before the next phase starts; in many cases different
people are responsible for each phase.

- The entire system is designed at once, during the design phase. The design is frozen at the end of this phase, and

the role of the subsequent phases is to flesh out and implement that design.

- The waterfall model rarely works well for software because software systems are more complex than physical systems. Large systems cannot be fully visualized before implementation, so initial designs often contain problems that appear later. However, the waterfall model is not structured to accommodate major design changes once implementation is underway.

<br/>
<br/>

### Agile

Agile development is an incremental software development approach in which the initial design focuses on a small subset of the overall functionality. This subset is designed, implemented, and then evaluated. Problems with the original design are discovered and corrected, then a few more features are designed, implemented and evaluated.

- Each iteration exposes problems with the existing design, which are fixed before the next set of features is designed.
- By spreading out the design in this way, problems with the initial design can be fixed while the system is still small

Software is malleabe enough to allow significant design changes midway though the implementation! In contrast, major design changes are much more
challenging for physical systems: for example, it would not be practical tochange the number of towers supporting a bridge in the middle of construction.

Incremental development means that software design is never done!

- Design happens continuously over the life of a system: developers should always be thinking about design issues. Incremental development also

means continuous redesign.

- The initial design for a system or component is almost never the best one; experience inevitably shows better ways to do things.

<br/>
<br/>

### 1.1

It’s easier to see design problems in someone else’s code than your own.

One of the best ways to improve your design skills is to learn to recognize red flags: signs that a piece of code is probably more complicated
than it needs to be.

The more alternatives you try before fixing the problem, the more you will learn.

Every rule has its exceptions, and every principle has its limits.

- If you take any design idea to its extreme, you will probably end up in a bad place.
- Beautiful designs reflect a balance between competing ideas and approaches.

<br/>
<br/>
<br/>

## Chapter 2 - Nature of complexity

The ability to recognize complexity is a crucial design skill.

It is easier to tell whether a design is simple than it is to create a simple design, but once you can recognize that a system is too complicated, you can use that ability to guide your design philosophy towards simplicity.

<br/>
<br/>

### 2.1 Definition

Complexity is anything related to the structure of a software system that makes it hard to understand and modify the system.

- If a software system is hard to understand and modify, then it is complicated; if it is easy to understand and modify, then it

is simple.

- In terms of cost and benefit. In a complex system, it takes a lot of work to implement even small improvements. In a simple system, larger improvements can be implemented with less effort.

- Of course, almost all large and sophisticated software systems are in fact hard to work on, so they also meet my definition of complexity, but

this need not necessarily be the case.

Complexity is determined by the activities that are most common.

- If a system has a few parts that are very complicated, but those parts almost never need to be touched, then they don’t have much impact on the overall complexity of the system.

Complexity is more apparent to readers than writers. If you write a piece of code and it seems simple to you, but other people think it is complex, then it is complex.

- The job as a developer is not just to create code that one can work with easily, but to create code that others can also work with easily.

<br/>
<br/>

### 2.2 Symptoms of complexity

1. Change amplification: The first symptom of complexity is that a seemingly simple change requires code modifications in many different places.
   - One of the goals of good design is to reduce the amount of code that is affected by each design decision, so design changes don’t require very many code modifications.

1. Cognitive load: The second symptom of complexity is cognitive load, which refers to how much a developer needs to know in order to complete a task.
   - A higher cognitive load means that developers have to spend more time learning the required information, and there is a greater risk of bugs because they have missed something important.

   - System designers sometimes assume that complexity can be measured by lines of code. They assume that if one implementation is shorter than another, then it must be simpler. However, this view ignores the costs associated with cognitive load. Sometimes an approach that requires more lines of code is actually simpler, because it reduces cognitive load.

1. Unknown unknowns: The third symptom of complexity is that it is not obvious which pieces of code must be modified to complete a task, or what information a developer must have to carry out the task successfully.

Of the three manifestations of complexity, unknown unknowns are the worst. An unknown unknown means that there is something you need to
know, but there is no way for you to find out what it is, or even whether there is an issue. You won’t find out about it until bugs appear after you make a change.

One of the most important goals of good design is for a system to be obvious. This is the opposite of high cognitive load and unknown unknowns. In an obvious system, a developer can quickly understand how the existing code works and what is required to make a change.

<br/>
<br/>

### 2.3 Causes of complexity

Complexity is caused by two things:

1. dependencies
1. obscurity

<br/>
<br/>

### Dependencies

Dependencies are a fundamental part of software and can’t be completely eliminated.

In fact, we intentionally introduce dependencies as part of the software design process. Every time you write a new class you create dependencies around the API for that class. However, one of the goals of software design is to reduce the number of dependencies and to make the dependencies that remain as simple and obvious as possible.

<br/>
<br/>

### Obscurity

Obscurity occurs when important information is not obvious.

- A simple example is a variable name that is so generic that it doesn’t carry much useful information (e.g., time).
- The documentation for a variable might not specify its units, so the only way to find out is to scan code for places where the variable is used.

Obscurity is often associated with dependencies, where it is not obvious that a dependency exists.

- For example, if a new error status is added to a system, it may be necessary to add an entry to a table holding string messages for each status, but the existence of the message table might not be obvious to a programmer looking at the status declaration. Inconsistency is also a major contributor to obscurity: if the same variable name is used for two different purposes, it won’t be obvious to developers which of these purposes a particular variable serves.

- In many cases, obscurity comes about because of inadequate documentation; Chapter 13 deals with this topic. However, obscurity is also a design issue. If a system has a clean and obvious design, then it will need less documentation. The need for extensive documentation is often a red flag that the design isn’t quite right. The best way to reduce obscurity is by simplifying the system design.

<br/>
<br/>

### 2.4 Complexity is incremental

Complexity isn’t caused by a single catastrophic error; it accumulates in lots of small chunks.
