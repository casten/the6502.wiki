# First Things First… What is a Computer?
Generally, a computer is a device that performs some logical or mathematical task for calculation.  Most computers today are electronic, but examples of mechanical computers have been found that were made some [2,000 years ago](https://en.wikipedia.org/wiki/Antikythera_mechanism).

Generally, one gives a computer some input or initial state, proceeds with the calculation, and then observes some output.  In more human terms, we ask it a question, let it do some work, and then it gives us an answer.

The variety of computers varies greatly from early [astronomical computers](https://en.wikipedia.org/wiki/Astrolabe), [calculation devices](https://en.wikipedia.org/wiki/Sector_(instrument)), [hydraulic computers](https://en.wikipedia.org/wiki/Phillips_Machine) like [automatic transmissions](https://www.youtube.com/watch?v=L7MrxcEjHbQ), up to more modern semiconductor based computers, and onward optical and biological computers.  

# What is a CPU?
A CPU is a part of a computer that is sort of the engine of the system.  Not all computers have CPUs, but as computers increase in complexity, it is a common functional abstraction.  Typical activities for a CPU are to direct input signals to some physical mechanism that performs a variety of actions based on those signals and produces some actionable result.

A common analogy used a CPU is that of the brain of the computer.  But it is much simpler than that.  The brain takes input from the rest of the body and handles processing and decision making, it also manages memory, handles a lot of regulation of the body, and probably a lot more than we understand today.  The brain also has a lot of preprogrammed behavior built in.

CPUs are largely a logic processors focused on performing simple logical or arithmetic operations.  However, managing a set of simple requirements is often not simple.  As such, in a computer, the CPU is often the most complex individual contributor as it does need to interact with or manage most of the other system components.

# What are the 6502 and 65C02?
Around 1975, an Engineer named Chuck Peddle and a team of engineers created a low cost CPU with good performance.  This, or variations of it, were used in the Apple II, Atari 2600, [Commodore 64](https://www.google.com/search?sca_esv=0cad35c59d313fc9&rlz=1C1ONGR_enUS1127US1127&cs=1&sxsrf=AE3TifMWu6CV8Tcgrq3ZvRoKptkd1drvWA%3A1755551513413&q=Commodore+64&sa=X&ved=2ahUKEwjZ7LOCo5WPAxVIBTQIHTEZAuEQxccNegQIBBAC&mstk=AUtExfADCKivzyiegvX3tRESaqTV1tmmrzenrFg5Xio4gqmrxhd7Kszt89YCP4wNqczKi9sqagwZH_r8T45tDdk0EMbg9EHsSQizQA0KEjy6ct27NP5dty4gCSWVjA6z42AI2cni9AJbPQCGCE-7QqoXVrZ0QzBExYChXu9coADXh_FV_PSFxbXiVeq7TL6JLxnmGx-kruXCLdINAV9ODh23sarQVVEUGxlFp9kx31LASSduL7GDhZBQp2fefpejigsa3xgrnSAJ4KPrBlaQ_Djxc_91&csui=3), the [Nintendo Entertainment System](https://www.google.com/search?sca_esv=0cad35c59d313fc9&rlz=1C1ONGR_enUS1127US1127&cs=1&sxsrf=AE3TifMWu6CV8Tcgrq3ZvRoKptkd1drvWA%3A1755551513413&q=Nintendo+Entertainment+System&sa=X&ved=2ahUKEwjZ7LOCo5WPAxVIBTQIHTEZAuEQxccNegQIBBAE&mstk=AUtExfADCKivzyiegvX3tRESaqTV1tmmrzenrFg5Xio4gqmrxhd7Kszt89YCP4wNqczKi9sqagwZH_r8T45tDdk0EMbg9EHsSQizQA0KEjy6ct27NP5dty4gCSWVjA6z42AI2cni9AJbPQCGCE-7QqoXVrZ0QzBExYChXu9coADXh_FV_PSFxbXiVeq7TL6JLxnmGx-kruXCLdINAV9ODh23sarQVVEUGxlFp9kx31LASSduL7GDhZBQp2fefpejigsa3xgrnSAJ4KPrBlaQ_Djxc_91&csui=3) and of course [Bender](https://spectrum.ieee.org/the-truth-about-benders-brain)!

It uses a simplified instruction set compared to competitors at the time.

The 65C02 is a modern version of the 6502 made by WDC that has some extra features that make it easier for us to work with in this workshop.