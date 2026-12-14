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