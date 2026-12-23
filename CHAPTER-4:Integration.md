# CHAPTER 4:Integration

---

## Looking for the Ideal Integration Technology

- There is a bewildering array of options out there for how one microservice can talk to
another. But which is the right one: SOAP? XML-RPC? REST? Protocol buffers

## Avoid Breaking Changes

- Every now and then, we may make a change that requires our consumers to also
change. We’ll discuss how to handle this later, but we want to pick technology that
ensures this happens as rarely as possible. For example, if a microservice adds new
fields to a piece of data it sends out, existing consumers shouldn’t be impacted.

## Keep Your APIs Technology-Agnostic

- If you have been in the IT industry for more than 15 minutes, you don’t need me to
tell you that we work in a space that is changing rapidly. The one certainty is change.
New tools, frameworks, and languages are coming out all the time, implementing
new ideas that can help us work faster and more effectively. Right now, you might be
a .NET shop. I am a big fan of keeping my options open, which is why I am such a fan of microser
vices. It is also why I think it is very important to ensure that you keep the APIs used
for communication between microservices technology-agnostic. This means avoiding
integration technology that dictates what technology stacks we can use to implement
our microservices.

## Make Your Service Simple for Consumers

- We want to make it easy for consumers to use our service. Having a beautifully fac
tored microservice doesn’t count for much if the cost of using it as a consumer is sky
high! So let’s think about what makes it easy for consumers to use our wonderful new
service. Ideally, we’d like to allow our clients full freedom in their technology choice,
but on the other hand, providing a client library can ease adoption. Often, however,
such libraries are incompatible with other things we want to achieve. 

## Hide Internal Implementation Detail

- We don’t want our consumers to be bound to our internal implementation. This leads
to increased coupling. This means that if we want to change something inside our
microservice, we can break our consumers by requiring them to also change. That
increases the cost of change—the exact result we are trying to avoid. It also means we
are less likely to want to make a change for fear of having to upgrade our consumers,
which can lead to increased technical debt within the service. So any technology that
pushes us to expose internal representation detail should be avoided.

## Interfacing with Customers

- Customer creation at first glance could be considered a simple set of CRUD opera
tions, but for most systems it is more complex than that. Enrolling a new customer
may need to kick off additional processes, like setting up financial payments or send
ing out welcome emails. And when we change or delete a customer, other business
processes might get triggered as well.
So with that in mind, we should look at some different ways in which we might want
to work with customers in our MusicCorp system.

## The Shared Database

- By far the most common form of integration that I or any of my colleagues see in the
industry is database (DB) integration. In this world, if other services want informa
tion from a service, they reach into the database. And if they want to change it, they
reach into the database! This is really simple when you first think about it, and is
probably the fastest form of integration to start with—which probably explains its
popularity.
First, we are allowing external parties to view and bind to internal implementation
details. The data structures I store in the DB are fair game to all; they are shared in
their entirety with all other parties with access to the database. If I decide to change
my schema to better represent my data, or make my system easier to maintain, I can
break my consumers. The DB is effectively a very large, shared API that is also quite
brittle. If I want to change the logic associated with, say, how the helpdesk manages
customers and this requires a change to the database, I have to be extremely careful
that I don’t break parts of the schema used by other services. This situation normally
results in requiring a large amount of regression testing.
Second, my consumers are tied to a specific technology choice. Perhaps right now it
makes sense to store customers in a relational database, so my consumers use an
appropriate (potentially DB-specific) driver to talk to it. What if over time we realize
we would be better off storing data in a nonrelational database? Can it make that
decision? So consumers are intimately tied to the implementation of the customer
service. As we discussed earlier, we really want to ensure that implementation detail is
hidden from consumers to allow our service a level of autonomy in terms of how it
changes its internals over time. Goodbye, loose coupling.

## Synchronous Versus Asynchronous

- Before we start diving into the specifics of different technology choices, we should
discuss one of the most important decisions we can make in terms of how services
collaborate. Should communication be synchronous or asynchronous? This funda
mental choice inevitably guides us toward certain implementation detail.
With synchronous communication, a call is made to a remote server, which blocks
until the operation completes. With asynchronous communication, the caller doesn’t
wait for the operation to complete before returning, and may not even care whether
or not the operation completes at all.

## Synchronous Versus Asynchronous

- With synchronous communication, a call is made to a remote server, which blocks
until the operation completes. With asynchronous communication, the caller doesn’t
wait for the operation to complete before returning, and may not even care whether
or not the operation completes at all.Synchronous communication can be easier to reason about. We know when things
have completed successfully or not. Asynchronous communication can be very useful
for long-running jobs, where keeping a connection open for a long period of time
between the client and server is impractical. It also works very well when you need
low latency, where blocking a call while waiting for the result can slow things down.
Due to the nature of mobile networks and devices, firing off requests and assuming
things have worked (unless told otherwise) can ensure that the UI remains responsive
even if the network is highly laggy. On the flipside, the technology to handle asyn
chronous communication can be a bit more involved, as we’ll discuss shortly.
These two different modes of communication can enable two different idiomatic
styles of collaboration: request/response or event-based. With request/response, a cli
ent initiates a request and waits for the response. This model clearly aligns well to
synchronous communication, but can work for asynchronous communication too.

## Orchestration Versus Choreography

- As we start to model more and more complex logic, we have to deal with the problem
of managing business processes that stretch across the boundary of individual serv
ices. And with microservices, we’ll hit this limit sooner than usual. Let’s take an
example from MusicCorp, and look at what happens when we create a customer:
1. A new record is created in the loyalty points bank for the customer.
2. Our postal system sends out a welcome pack.
3. We send a welcome email to the customer.When it comes to actually implementing this flow, there are two styles of architecture
we could follow. With orchestration, we rely on a central brain to guide and drive the
process, much like the conductor in an orchestra. With choreography, we inform
each part of the system of its job, and let it work out the details, like dancers all find
ing their way and reacting to others around them in a ballet.

## Remote Procedure Calls

- Remote procedure call refers to the technique of making a local call and having it exe
cute on a remote service somewhere. There are a number of different types of RPC
technology out there. Some of this technology relies on having an interface definition
(SOAP, Thrift, protocol buffers). The use of a separate interface definition can make it
easier to generate client and server stubs for different technology stacks, so, for exam
ple, I could have a Java server exposing a SOAP interface, and a .NET client generated
from the Web Service Definition Language (WSDL) definition of the interface. Other
technology, like Java RMI, calls for a tighter coupling between the client and server,
requiring that both use the same underlying technology but avoid the need for a
shared interface definition. All these technologies, however, have the same, core char
acteristic in that they make a local call look like a remote call.
Many of these technologies are binary in nature, like Java RMI, Thrift, or protocol
buffers, while SOAP uses XML for its message formats. Some implementations are
tied to a specific networking protocol (like SOAP, which makes nominal use of
HTTP), whereas others might allow you to use different types of networking proto
cols, which themselves can provide additional features. For example, TCP offers
guarantees about delivery, whereas UDP doesn’t but has a much lower overhead. This
can allow you to use different networking technology for different use cases.

## Technology Coupling

- Some RPC mechanisms, like Java RMI, are heavily tied to a specific platform, which
can limit which technology can be used in the client and server. Thrift and protocol
buffers have an impressive amount of support for alternative languages, which can
reduce this downside somewhat, but be aware that sometimes RPC technology comes
with restrictions on interoperability.
In a way, this technology coupling can be a form of exposing internal technical imple
mentation details. For example, the use of RMI ties not only the client to the JVM,
but the server too.

## Local Calls Are Not Like Remote Calls

- The core idea of RPC is to hide the complexity of a remote call. Many implementa
tions of RPC, though, hide too much. The drive in some forms of RPC to make
remote method calls look like local method calls hides the fact that these two things
are very different. I can make large numbers of local, in-process calls without worry
ing overly about the performance. With RPC, though, the cost of marshalling and un
marshalling payloads can be significant, not to mention the time taken to send things
over the network. This means you need to think differently about API design for
remote interfaces versus local interfaces. Just taking a local API and trying to make it
a service boundary without any more thought is likely to get you in trouble. In some
of the worst examples, developers may be using remote calls without knowing it if the
abstraction is overly opaque.

## Brittleness

- Some of the most popular implementations of RPC can lead to some nasty forms of
brittleness, Java’s RMI being a very good example. Let’s consider a very simple Java
interface that we have decided to make a remote API for our customer service.
 declares the methods we are going to expose remotely. Java RMI then
generates the client and server stubs for our method.

## Is RPC Terrible?

- Despite its shortcomings, I wouldn’t go so far as to call RPC terrible. Some of the
common implementations that I have encountered can lead to the sorts of problems I
have outlined here. Due to the challenges of using RMI, I would certainly give that
technology a wide berth. Many operations fall quite nicely into the RPC-based model,
and more modern mechanisms like protocol buffers or Thrift mitigate some of sins of
the past by avoiding the need for lock-step releases of client and server code.
Just be aware of some of the potential pitfalls associated with RPC if you’re going to
pick this model. Don’t abstract your remote calls to the point where the network is
completely hidden, and ensure that you can evolve the server interface without hav
ing to insist on lock-step upgrades for clients. Finding the right balance for your cli
ent code is important, for example. Make sure your clients aren’t oblivious to the fact
that a network call is going to be made. Client libraries are often used in the context
of RPC, and if not structured right they can be problematic. We’ll talk more about
them shortly.
Compared to database integration, RPC is certainly an improvement when we think
about options for request/response collaboration. But there’s another option to con
sider.

## REST

- REpresentational State Transfer (REST) is an architectural style inspired by the Web.
There are many principles and constraints behind the REST style, but we are going to
focus on those that really help us when we face integration challenges in a microservi
ces world, and when we’re looking for an alternative style to RPC for our service
interfaces.
Most important is the concept of resources. You can think of a resource as a thing
that the service itself knows about, like a Customer. The server creates different repre
sentations of this Customer on request. How a resource is shown externally iscompletely decoupled from how it is stored internally. A client might ask for a JSON
representation of a Customer, for example, even if it is stored in a completely different
format. Once a client has a representation of this Customer, it can then make requests
to change it, and the server may or may not comply with them.
There are many different styles of REST, and I touch only briefly on them here. I
strongly recommend you take a look at the Richardson Maturity Model, where the
different styles of REST are compared.

## REST and HTTP

- HTTP itself defines some useful capabilities that play very well with the REST style.
For example, the HTTP verbs (e.g., GET, POST, and PUT) already have well
understood meanings in the HTTP specification as to how they should work with
resources. The REST architectural style actually tells us that methods should behave
the same way on all resources, and the HTTP specification happens to define a bunch
of methods we can use. GET retrieves a resource in an idempotent way, and POST
creates a new resource. This means we can avoid lots of different createCustomer or
editCustomer methods. Instead, we can simply POST a customer representation to
request that the server create a new resource, and initiate a GET request to retrieve a
representation of a resource. Conceptually, there is one endpoint in the form of a
Customer resource in these cases, and the operations we can carry out upon it are
baked into the HTTP protocol.
HTTP also brings a large ecosystem of supporting tools and technology. We get to
use HTTP caching proxies like Varnish and load balancers like mod_proxy, and
many monitoring tools already have lots of support for HTTP out of the box. These
building blocks allow us to handle large volumes of HTTP traffic and route them
smartly, in a fairly transparent way. We also get to use all the available security con
trols with HTTP to secure our communications. From basic auth to client certs, the
HTTP ecosystem gives us lots of tools to make the security process easier, and we’ll
explore that topic more in Chapter 9. That said, to get these benefits, you have to use
HTTP well. Use it badly, and it can be as insecure and hard to scale as any other tech
nology out there. Use it right, though, and you get a lot of help.
Note that HTTP can be used to implement RPC too. SOAP, for example, gets routed
over HTTP, but unfortunately uses very little of the specification. Verbs are ignored,
as are simple things like HTTP error codes. All too often, it seems, the existing, well
understood standards and technology are ignored in favor of new standards that can
only be implemented using brand-new technology—conveniently provided by the
same companies that help design the new standards in the first place!

## Hypermedia As the Engine of Application State

- Another principle introduced in REST that can help us avoid the coupling between
client and server is the concept of hypermedia as the engine of application state (often
abbreviated as HATEOAS, and boy, did it need an abbreviation). This is fairly dense
wording and a fairly interesting concept, so let’s break it down a bit.
Hypermedia is a concept whereby a piece of content contains links to various other
pieces of content in a variety of formats (e.g., text, images, sounds). This should be
pretty familiar to you, as it’s what the average web page does: you follow links, which
are a form of hypermedia controls, to see related content. The idea behind HATEOAS
is that clients should perform interactions (potentially leading to state transitions)
with the server via these links to other resources. It doesn’t need to know where
exactly customers live on the server by knowing which URI to hit; instead, the client
looks for and navigates links to find what it needs.
This is a bit of an odd concept, so let’s first step back and consider how people inter
act with a web page, which we’ve already established is rich with hypermedia controls.
Think of the Amazon.com shopping site. The location of the shopping cart has
changed over time. The graphic has changed. The link has changed. But as humans
we are smart enough to still see a shopping cart, know what it is, and interact with it.
We have an understanding of what a shopping cart means, even if the exact form and
underlying control used to represent it has changed. We know that if we want to view
the cart, this is the control we want to interact with. This is why web pages can
change incrementally over time. As long as these implicit contracts between the cus
tomer and the website are still met, changes don’t need to be breaking changes.