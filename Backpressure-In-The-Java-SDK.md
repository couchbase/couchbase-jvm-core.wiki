*This is a work in progress*

More and more people are running into a `BackpressureException` raised by the Java SDK and there has been some confusion on why it is returned and what impact it has on their system. This post will first introduce some fundamental architectural concepts and then will show you how to deal with such an exception the right way.

Let's first start with fundamentals and even some math. Don't worry, it's not that bad.

# Little's Law and (Un)bounded queues
In every system you have queues, and in practice there is not much you can do about it. Every time the arrival rate of new work is greater than the time it actually takes to process the work makes it necessary to queue it. Even if you are not explicitly defining a queue in your code, other parts of the software stack will do that for you (the JVM, the OS,...). 

A theorem stated by [John Little](http://en.wikipedia.org/wiki/John_Little_(academic)), commonly referred to as [Little's Law](http://en.wikipedia.org/wiki/Little%27s_law) states:

> The long-term average number of customers in a stable system L is equal to the long-term average effective arrival > rate, λ, multiplied by the (Palm‑)average time a customer spends in the system, W; 
>
> or expressed algebraically: **L = λW**.

Here is a practical example with the Java SDK. Let's say we have a steady arrival rate `λ` of 1000 requests per second and we know that a request takes 1ms to be completed (our `W`) we can assert that we will have an average of 1 request being processed at any point in time in the Java SDK.

Now in practice what this means that any given system you deploy into production has a fixed `L` which is determined by lots of factors (hardware, software, application code,...). Also, your processing time is more or less static (of course it can vary slightly because of networking blips and others, but in a stable system these kinds of metrics should be stable). The one thing you very often can't determine is the arrival rate. If you turn the formula around you can easily calculate your maximum arrival rate that your system is able to handle, and if you run over that limit you are running an unstable system which is very likely to not perform within the needed SLAs.

> Your system capacity divided by the time it takes to handle requests gives you a maximum arrival rate that still
> keeps the system stable.
>
> or expressed algebraically: **λ = L/W**

So if we have determined that requests take 500ms to process and we can have 1000 concurrent users, our maximum arrival rate of 2 requests per ms or 2000 requests per second. Anything above that will put the system into an overload condition.

Now when you are running into this condition you have two options: accept the request and form a queue or immediately reject the request. If you are deciding to queue up request and your arrival rate outpaces the processing time for a longer period, the queue will keep growing. Here is the problem with it:

The calling system has no idea that a queue is been forming and it will see longer and longer response times. As it turns out, in general the caller has a much clearer picture of what it is expecting and in which timeframe it needs a response. So it always better to push back very quickly and give the caller the opportunity to either retry or fail as well and therefore propagate the error to its caller.

If you think about it for some time, it's quite natural. Imagine it is quite late in the day and you suddenly remember that you need to send a letter (like, a real one on paper). You know that the post office is still open for 20 minutes, but it's okay since it's only a 5 minute walk. As you approach the post office you see that a long queue has been formed inside and you immediately see you're not going to get served until the post office closes. Would you queue nonetheless or just give up and retry tomorrow?

With that knowledge you are now equipped to learn more about the SDK architecture.

# The Request RingBuffer and it's Impact
Here is a simplified model of how the Couchbase Java SDK works internally (specifically this is part of the `core-io` package):

![core architecture short](https://cloud.githubusercontent.com/assets/29086/6808548/7ef27aaa-d24c-11e4-8c95-d1f0c51b3c82.png)

The most important part is the `Request RingBuffer` at the very top. It works like a bounded queue and in addition  it pools objects of a fixed size for greater GC efficiency. If you want to learn more about the details you can check out the [Disruptor documentation](https://lmax-exchange.github.io/disruptor/).

The RingBuffer has a fixed size which is around 16k by default and you can tune it on the `CouchbaseEnvironment` class. Your application layer is pushing operations into one side of the RingBuffer, filling it up. On the other side the Locator logic pulls data out of the RingBuffer (potentially in batches) and sends it down to the IO layer. Once a response arrives we are taking it off the IO layer, pushing it into another RingBuffer (to again decouple the IO layer from the actual application execution threads) and then completing the `Observable`.

Here is where Little's Law greets us again. If your application layer pushes requests (for whatever reason) faster into the RingBuffer than the Locator logic can take it out, something needs to happen. One way would be to just let a queue growing, but as I said before it's not the best idea. So instead, once the RingBuffer is full instead of queueing it somewhere else the `Observable` will be immediately errored with a `BackpressureException`. There you have it. The SDK is signalling you:

> The arrival rate of incoming request is greater than the processing time, please consider doing something else with them.

Instead of giving all requests a bad experience (latency), we better fail some of them quickly and serve the others well too.

Now the next question is: what should you do when you see such an exception?

# Handling a BackpressureException
todo: recommendations here fail fast/ intelligent retry with backoff (linear, fixed, exponential with ceilings,..)