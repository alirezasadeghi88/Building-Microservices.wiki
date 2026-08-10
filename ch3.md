Loose Coupling
When services are loosely coupled, a change to one service should not require achange to another. The whole point of a microservice is being able to make a changeto one service and deploy it, without needing to change any other part of the system.
 A classic mistake is to pick an integrationstyle that tightly binds one service to another, causing changes inside the service to
require a change to consumers.
A loosely coupled service knows as little as it needs to about the services with which it
collaborates.

High Cohesion
In high coherence we need to separate related and unrelated behaviors. If we want to change a behavior we need to change it in one place and propagate it. If we change that change in many different places we need to propagate many services to change the behavior. Making changes in many places slows down the application and deploying a large number of services is risky.
So we want to find boundaries within our problem domain that help ensure that
related behavior is in one place, and that communicate with other boundaries as
loosely as possible.


Modules and Services
By thinking clearly about what models should be shared, and not sharing our internal
representations, we avoid one of the potential pitfalls that can result in tight coupling
(the opposite of what we want). We have also identified a boundary within our
domain where all like-minded business capabilities should live, giving us the high
cohesion we want. These bounded contexts, then, lend themselves extremely well to
being compositional boundaries.we have the option of using modules within a process
boundary to keep related code together and attempt to reduce the coupling to other
modules in the system. When you’re starting out on a new codebase, this is probably
a good place to begin. So once you have found your bounded contexts in your
domain, make sure they are modeled within your codebase as modules, with shared
and hidden models