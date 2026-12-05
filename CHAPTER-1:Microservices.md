# CHAPTER 1:Microservices

---

## What Are Microservices?

- Microservices are small, autonomous services that work together.

---

## Small, and Focused on Doing One Thing Well

- Codebases grow as we write code to add new features. Over time, it can be difficult to
know where a change needs to be made because the codebase is so large. Despite a
drive for clear, modular monolithic codebases, all too often these arbitrary in-process
boundaries break down. Code related to similar functions starts to become spread all
over, making fixing bugs or implementations more difficult.
Within a monolithic system, we fight against these forces by trying to ensure our
code is more cohesive, often by creating abstractions or modules. Cohesion—the
drive to have related code grouped together—is an important concept when we think
about microservices. 
Microservices take this same approach to independent services. We focus our service
boundaries on business boundaries, making it obvious where code lives for a given
piece of functionality. 

---

## Autonomous

- Our microservice is a separate entity. It might be deployed as an isolated service on a
platform as a service (PAAS), or it might be its own operating system process. We try
to avoid packing multiple services onto the same machine, although the definition of
machine in today’s world is pretty hazy! As we’ll discuss later, although this isolation
can add some overhead, the resulting simplicity makes our distributed system much
easier to reason about, and newer technologies are able to mitigate many of the chal
lenges associated with this form of deployment.
All communication between the services themselves are via network calls, to enforce
separation between the services and avoid the perils of tight coupling.
These services need to be able to change independently of each other, and be
deployed by themselves without requiring consumers to change.
Our service exposes an application programming interface (API), and collaborating
services communicate with us via those APIs.
To do decoupling well, you’ll need to model your services right and get the APIs
right.

---

## Key Benefits

- The benefits of microservices are many and varied. Many of these benefits can be laid
at the door of any distributed system. Microservices, however, tend to achieve these
benefits to a greater degree primarily due to how far they take the concepts behind
distributed systems and service-oriented architecture.

---

## Technology Heterogeneity

- With a system composed of multiple, collaborating services, we can decide to use dif
ferent technologies inside each one. This allows us to pick the right tool for each job,
rather than having to select a more standardized, one-size-fits-all approach that often
ends up being the lowest common denominator.
If one part of our system needs to improve its performance, we might decide to use a
different technology stack that is better able to achieve the performance levels
required. We may also decide that how we store our data needs to change for different
parts of our system. With microservices, we are also able to adopt technology more quickly, and under
stand how new advancements may help us. One of the biggest barriers to trying out
and adopting new technology is the risks associated with it. With a monolithic appli
cation, if I want to try a new programming language, database, or framework, any
change will impact a large amount of my system. With a system consisting of multiple
services, I have multiple new places in which to try out a new piece of technology. I
can pick a service that is perhaps lowest risk and use the technology there, knowing
that I can limit any potential negative impact. Many organizations find this ability to
more quickly absorb new technologies to be a real advantage for them.

---

## Resilience

- A key concept in resilience engineering is the bulkhead. If one component of a system
fails, but that failure doesn’t cascade, you can isolate the problem and the rest of the
system can carry on working. Service boundaries become your obvious bulkheads. In
a monolithic service, if the service fails, everything stops working. With a monolithic
system, we can run on multiple machines to reduce our chance of failure, but with
microservices, we can build systems that handle the total failure of services and
degrade functionality accordingly.To ensure our microservice systems can properly
embrace this improved resilience, we need to understand the new sources of failure
that distributed systems have to deal with. Networks can and will fail, as will
machines. We need to know how to handle this, and what impact (if any) it should
have on the end user of our software.

---

## Scaling

- With a large, monolithic service, we have to scale everything together. One small part
of our overall system is constrained in performance, but if that behavior is locked up
in a giant monolithic application, we have to handle scaling everything as a piece.
With smaller services, we can just scale those services that need scaling, allowing us
to run other parts of the system on smaller

---

## Ease of Deployment

- A one-line change to a million-line-long monolithic application requires the whole
application to be deployed in order to release the change. That could be a large
impact, high-risk deployment. In practice, large-impact, high-risk deployments end
up happening infrequently due to understandable fear. Unfortunately, this means that
our changes build up and build up between releases, until the new version of our
application hitting production has masses of changes. And the bigger the delta
between releases, the higher the risk that we’ll get something wrong!
With microservices, we can make a change to a single service and deploy it independ
ently of the rest of the system. This allows us to get our code deployed faster. If a
problem does occur, it can be isolated quickly to an individual service, making fast
rollback easy to achieve.

---

## Organizational Alignment

- Microservices allow us to better align our architecture to our organization, helping us
minimize the number of people working on any one codebase to hit the sweet spot of
team size and productivity. We can also shift ownership of services between teams to
try to keep people working on one service colocated.

---

## Composability

- One of the key promises of distributed systems and service-oriented architectures is
that we open up opportunities for reuse of functionality. With microservices, we
allow for our functionality to be consumed in different ways for different purposes.
With microservices, think of us opening up seams in our system that are addressable
by outside parties. As circumstances change, we can build things in different ways.
With a monolithic application, I often have one coarse-grained seam that can be used
from the outside. If I want to break that up to get something more useful, I’ll need a
hammer! 

---

## Optimizing for Replaceability

- Teams using microservice approaches are comfortable with completely rewriting
services when required, and just killing a service when it is no longer needed. When a
codebase is just a few hundred lines long, it is difficult for people to become emotion
ally attached to it, and the cost of replacing it is pretty small.

---

## What About Service-Oriented Architecture?

- Service-oriented architecture (SOA) is a design approach where multiple services col
laborate to provide some end set of capabilities. A service here typically means a com
pletely separate operating system process. Communication between these services
occurs via calls across a network rather than method calls within a process boundary.
SOA emerged as an approach to combat the challenges of the large monolithic appli
cations. It is an approach that aims to promote the reusability of software;

---

## Other Decompositional Techniques

- many of the advantages of a microservice-based architec
ture come from its granular nature and the fact that it gives you many more choices
as to how to solve problems.

---

## Shared Libraries

- Libraries give you a way to share functionality between teams and services.
Teams can organize themselves around these libraries, and the libraries themselves
can be reused. But there are some drawbacks.
First, you lose true technology heterogeneity. The library typically has to be in the
same language, or at the very least run on the same platform. Second, the ease with
which you can scale parts of your system independently from each other is curtailed.
Next, unless you’re using dynamically linked libraries, you cannot deploy a new
library without redeploying the entire process, so your ability to deploy changes in
isolation is reduced. And perhaps the kicker is that you lack the obvious seams
around which to erect architectural safety measures to ensure system resiliency.

---

## Modules

- Some languages provide their own modular decomposition techniques that go
beyond simple libraries. They allow some lifecycle management of the modules, such
that they can be deployed into a running process, allowing you to make changes
without taking the whole process down.
The Open Source Gateway Initiative (OSGI) is worth calling out as one technology
specific approach to modular decomposition. 