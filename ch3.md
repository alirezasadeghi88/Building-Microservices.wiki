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

The Technical Boundary
It can be useful to look at what can go wrong when services are modeled incorrectly.The team, and system, had grown. Originally one person’s vision, the system had taken on more and more features, and more and more users. Eventually, the organi
zation decided to increase the capacity of the team by having a new group of develop
ers based in Brazil take on some of the work. The system got split up, with the front
half of the application being essentially statelessThe back half of the system was simply a remote proce
dure call (RPC) interface over a data store. Essentially, imagine you’d taken a
repository layer in your codebase and made this a separate service.Changes frequently had to be made to both services. Both services spoke in terms of
low-level, RPC-style method calls, which were overly brittle  The service interface was also very chatty too, resulting in performance
issues. This resulted in the need for elaborate RPC-batching mechanisms. I called this
onion architecture, as it had lots of layers and made me cry when we had to cut
through it.
Now on the face of it, the idea of splitting the previously monolithic system along
geographical/organizational lines makes perfect sense  Here, however, rather than taking a vertical, business-focused slice through the
stack, the team picked what was previously an in-process API and made a horizontal
slice.
Making decisions to model service boundaries along technical seams isn’t always
wrong. I have certainly seen this make lots of sense when an organization is looking
to achieve certain performance objectives, for example. However, it should be your
secondary driver for finding these seams, not your primary one.
