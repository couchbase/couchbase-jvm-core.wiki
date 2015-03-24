More and more people are running into a `BackpressureException` raised by the Java SDK and there has been some confusion on why it is returned and what impact it has on their system. This post will first introduce some fundamental architectural concepts and then will show you how to deal with such an exception the right way.

Let's first start with fundamentals and even some math. Don't worry, it's not that bad.

# Little's Law and (Un)bounded queues
In every system you have queues, and in practice there is not much you can do about it. Every time the arrival rate of new work is greater than the time it actually takes to process the work makes it necessary to queue it. Even if you are not explicitly defining a queue in your code, other parts of the software stack will do that for you (the JVM, the OS,...). 

A theorem stated by [John Little](http://en.wikipedia.org/wiki/John_Little_(academic)), commonly referred to as [Little's Law](http://en.wikipedia.org/wiki/Little%27s_law) states:

> The long-term average number of customers in a stable system L is equal to the long-term average effective arrival > rate, λ, multiplied by the (Palm‑)average time a customer spends in the system, W; 
>
> or expressed algebraically: **L = > λW**.


