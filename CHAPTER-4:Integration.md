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