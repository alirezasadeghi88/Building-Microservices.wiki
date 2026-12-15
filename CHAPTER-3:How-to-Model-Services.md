# CHAPTER 3:How to Model Services

---

## What Makes a Good Service?

- But just in case you aren’t that (un)fortu
nate, I want you to focus on two key concepts: loose coupling and high cohesion.
Despite the fact that these two terms are used a lot, especially in the context of object
oriented systems, it is worth discussing what they mean in terms of microservices.

## Loose Coupling

- When services are loosely coupled, a change to one service should not require a
change to another. The whole point of a microservice is being able to make a change
to one service and deploy it, without needing to change any other part of the system.
This is really quite important.
What sort of things cause tight coupling? A classic mistake is to pick an integration
style that tightly binds one service to another, causing changes inside the service to
require a change to consumers.A loosely coupled service knows as little as it needs to about the services with which it
collaborates.

## High Cohesion

- We want related behavior to sit together, and unrelated behavior to sit elsewhere.
Why? Well, if we want to change behavior, we want to be able to change it in one
place, and release that change as soon as possible. If we have to change that behavior
in lots of different places, we’ll have to release lots of different services (perhaps at the
same time) to deliver that change. Making changes in lots of different places is slower,
and deploying lots of services at once is risky—both of which we want to avoid.
So we want to find boundaries within our problem domain that help ensure that
related behavior is in one place, and that communicate with other boundaries as
loosely as possible.

## The Bounded Context

- bounded context. The idea is that any given domain consists of multiple bounded contexts, and
residing within each are things (Eric uses the word model a lot, which is probably bet
ter than things) that do not need to be communicated outside as well as things that
are shared externally with other bounded contexts.Each bounded context has an
explicit interface, where it decides what models to share with other contexts.
Another definition of bounded contexts I like is “a specific responsibility enforced by
explicit boundaries.”

## Shared and Hidden Models

- For MusicCorp, we can then consider the finance department and the warehouse to
be two separate bounded contexts. They both have an explicit interface to the outside
world (in terms of inventory reports, pay slips, etc.), and they have details that only
they need to know about (forklift trucks, calculators).
Now the finance department doesn’t need to know about the detailed inner workings
of the warehouse. It does need to know some things

## Modules and Services

- By thinking clearly about what models should be shared, and not sharing our internal
representations, we avoid one of the potential pitfalls that can result in tight coupling
(the opposite of what we want). We have also identified a boundary within our
domain where all like-minded business capabilities should live, giving us the high
cohesion we want. These bounded contexts, then, lend themselves extremely well to
being compositional boundaries.we have the option of using modules within a process
boundary to keep related code together and attempt to reduce the coupling to other
modules in the system.