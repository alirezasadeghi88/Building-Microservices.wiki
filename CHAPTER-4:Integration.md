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