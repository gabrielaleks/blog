+++
author = "Gabriel Aleksandravicius"
title = '"A Philosophy of Software Design" by John Ousterhout'
date = "2026-12-01"
tags = [
  "design",
  "architecture"
]
categories = [
  "book"
]
+++

💬 This page is in progress as I'm still reading this book

# Introduction
## The author: John Ousterhout
...

# Quotes and Notes
## Chapter 1 - Introduction
> The incremental approach works for software because software is malleable enough to allow significant changes partway through implementation. In contrast, major design changes are much more challenging for physical systems: for example, it would not be practical to change the number of towers supporting a bridge in the middle of construction.

> Incremental development means that software design is never done. (...) it also means continuous redesign. The initial design for a system or component is almost never the best one.

> This book has two overall goals. The first is to describe the nature of software complexity. (...) The second, and more challenging, goal is to present techniques you can use during the software development process to minimize complexity.

## Chapter 2 - The Nature of Complexity
> Complexity is anything related to the structure of a sofware system that makes it hard to **understand** and **modify** the system.

> Complexity is determined by the activities that are most common. If a system has a few parts that are very complicated, but those parts almost never need to be touched, then they don't have much impact on the overall complexity of the system.

> One of the goals of good design is to reduce the amount of code that is affected by each design decision, so design changes don't require very many code modifications.

Symptoms of complexity:
- Change amplification: A seemingly simple change requires code modifications in many places.
- Cognitive load: How much a developer needs to know in order to complete a task.
- Unknown unknowns: When it's not obvious which pieces of code must be modified to complete a task or what information a developer must have to carry out the task successfully. (...) One of the most important goals of good design is for a system to be obvious.

> Dependencies are a fundamental part of software and can't be completely eliminated. (...) However, one of the goals of software design is to reduce the number of dependencies and to make the dependencies that remain as simple and obvious as possible.

## Chapter 3 - Working Code isn't Enough
> **Tactical programming**: your main focus is to get something working. The problem is that it is short-sighted. (...) You tell yourself that it's ok to add a bit of complexity or introducea small kludge or two, if that allows the current task to be completed more quickly. This is how systems become complicated.

> It's not acceptable to introduce unnecessary complexities in order to finish your current task faster. The most important thing is the long-term structure of the system. (..) Your primary goal must be to produce a great design, which also happens to work. This is **strategic programming**.

> Strategic programming requires an investment mindset. (...) Some of the investments will be proactive [when you take extra time to improve design or write documentation]. Other investments will be reactive [there will inevitably be mistakes in your design, so instead of ignoring them, take extra time to fix them].

> The term technical debt is often used to describe the problems caused by tactical programming. By programming tactically you are borrowing time from the future: development will go more quickly now, but more slowly later on. As with financial debt, the amount you pay back will exceed the amount you borrowed.

## Chapter 4 - Modules Should be Deep
> Modules must work together by calling each other's functions or methods. As a result, modules must know something about each other. (...) The goal of modular design is to minimize the dependencies between modules.

> The best modules are those whose interfaces are much simpler than their implementations.

He defines a module's interface by the type of information it contains:
- Formal: What's specified explicitly in the code and can (generally) be inforced by the programming language (e.g. a method is defined by its signature and a class is defined by the signature of its methods + names and types of attributes)
- Informal: Not specified in a way that can be understood or enforced by the programming language. This includes the high level behavior of an interface and constraints on the usage of a class (e.g. one method must be used before another). "If a developer needs to know a particular piece of information in order to use a module, then that information is part of the module's interface".

> An **abstraction** is a simplified view of an entity, which omits unimportant details. Abstractions are useful because they make it easier for us to think about and manipulate complex things. (...) The word "unimportant" is crucial.

> An abstraction can go wrong in two ways. First, it can include details that are not really important [overcomplicating things]. (...) Second, an abstraction can omit details that really are important [obscurity].

> **Deep modules**: the best modules are those that provide powerful functionality yet have simple interfaces.

> Module depth is a way of thinking about cost versus benefit. The benefit provided by a module is its functionality. The cost of a module is its interface. The smaller and simpler the interface, the less complexity that it introduces.

Example he gives of a deep interface: mechanism for I/O provided by the Unix OS and descendants. There are five basic system calls for IO, and all contain simple signatures: open, read, write, lseek and close. This mechanism is easy to use, yet hides "significant implementation complexity".

> **Shallow modules**: a module whose interface is relatively complex in comparison to the functionality that it provides.

Example he gives of a shallow interface: a class that implements linked lists. Since it doesn't take much code to create, update and delete a linked list, its abstraction doesn't hide a lot of details. In fact, the interface of this class is "nearly as great as the complexity of its implementation".

> Shallow classes like linked lists are sometimes unavoidable and they can still be useful, but they don't provide much leverage against complexity.

> **Classitis** may result in classes that are individually simple, but it increases the complexity of the overall system. Small classes don't contribute much functionality, so there have to be a lot of them, each with its own interface.

> Interfaces should be designed to make the common case as simple as possible. For the few situations where X is not desirable, the library can provide a mechanism to disable it. Any mechanism to disable X should be cleanly separated in the interface [in the book, X is buffering as he's talking about I/O in Java].

## Chapter 5 - Information Hiding (and Leakage)
> **Information hiding**: each module should encapsulate a few pieces of knowledge, which represent design decisions. The knowledge is embedded in the module's implementation but does not appear in its interface, so it is not visible to other modules.

> **Information leakage**: when a design decision is reflected in multiple modules. This creates a dependency between the modules: any changes to that design decision will require changes to all of the involved modules.

Example of information leakage: two classes that have knowledge of a particular file format. If the format changes, both classes will have to be modified.

> Information leakage is one of the most important red flags in software design.

His suggestions on handling information leakage between classes:
- **Merging** the classes into a single class *if* they are small and tied to the information being leaked.
- **Extracting** the information of the affected classes and creating a new one that encapsulates the leaked information.

> **Temporal decomposition**: When designing modules, focus on the knowledge that's needed to perform each task, not the order in which tasks occur [but he mentions that order matters and will eventually be reflected somewhere in the code].

> Information hiding can be improved by making a class slightly larger. (...) rather than having separate methods for each of three steps of a computation, have a single method that performs the entire computation. This can result in a simpler interface. (...) The combined class is deeper than the original classes (or methods).

> It's important to avoid exposing internal data structures as much as possible. When implementations are modified, the changes often involve changes in the representation of key data structures (to improve performance, for example).

> Defaults are an example of partial information hiding: in the normal case, the caller need not be aware of the existence of the defaulted item. In the rare cases where a caller needs to override a default, it will have to know about the value, and it can invoke a special method to modify it. (...) Whenever possible, classes should "do the right thing" without being explicitly asked.

> As a software designer, your goal should be to minimize the amount of information needed outside a module; for example, if a module can automatically adjust its configuration, that is better than exposing configuration parameters. But, it's important to recognize which information is needed outside a module and make sure it is exposed.

## Chapter 6 - General-Purpose Modules are Deeper
This chapter talks about general-purpose x special-purpose modules, and determining the sweet spot between the two. On one hand, general-purpuse modules fit the mindset discussed in the previous chapters. On the other hand, it's not always easy to know what the future needs, so making a module **too** general can be difficult and/or unnecessary. So, the alternative is to build something that fits today's needs and adjust it later. John argues, though, that through his years of teaching a software design course he went from favoring a special-purpose approach at first to building something more general.
