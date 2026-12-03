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
