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
