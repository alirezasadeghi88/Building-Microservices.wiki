# CHAPTER 2:The Evolutionary Architect

---

## Zoning

- These are our service boundaries, or perhaps coarse-grained groups of
services. That means we need to spend time think
ing about how our services talk to each other, or ensuring that we can properly moni
tor the overall health of our system.Similarly, if each team picks a completely dif
ferent data store, you may find yourself lacking enough experience to run any of them
at scale.Between services is where things can get messy, however.

---

## A Principled Approach

- Making decisions in system design is all about trade-offs, and microservice architec
tures give us lots of trade-offs to make! 

---

## Strategic Goals

-  Strategic goals should speak to where your company is
going, and how it sees itself as best making its customers happy. 
These will be high
level goals, and may not include technology at all. They could be defined at a com
pany level or a division level.The key is that this is where your organization is headed, so you need to
make sure the technology is aligned to it.

---

## Principles

- Principles are rules you have made in order to align what you are doing to some
larger goal, and will sometimes change.The more princi
ples you have, the greater the chance that they overlap or contradict each other.A
constraint is really something that is very hard (or virtually impossible) to change,
whereas principles are things we decide to choose.  You may decide to explicitly call
out those things that are principles versus those that are constraints, to help indicate
those things you really can’t change.

---

## Practices

- Our practices are how we ensure our principles are being carried out. They are a set
of detailed, practical guidance for performing tasks. They will often be technology
specific, and should be low level enough that any developer can understand them.
Practices could include coding guidelines, the fact that all log data needs to be cap
tured centrally, or that HTTP/REST is the standard integration style. Due to their
technical nature, practices will often change more often than principles.

---

## Combining Principles and Practices

- One person’s principles are another’s practices. The key point is that there is value in having overarching ideas that guide how the
system evolves, and in having enough detail so that people know how to implement
those ideas. For a small enough group, perhaps a single team, combining principles
and practices might be OK. However, for larger organizations, where the technology
and working practices may differ, you may want a different set of practices in differ
ent places, as long as they both map to a common set of principles.

---

## The Required Standard

- When you’re working through your practices and thinking about the trade-offs you
need to make, one of the core balances to find is how much variability to allow in
your system. One of the key ways to identify what should be constant from service to
service is to define what a well-behaved, good service looks like.

---

## Monitoring

- It is essential that we are able to draw up coherent, cross-service views of our system
health. This has to be a system-wide view, not a service-specific view.
 knowing the health of an individual service is useful, but often only
when you’re trying to diagnose a wider problem or understand a larger trend.

---

## Interfaces

- Picking a small number of defined interface technologies helps integrate new con
sumers. Having one standard is a good number.

---

## Architectural Safety

- We cannot afford for one badly behaved service to ruin the party for everyone. We
have to ensure that our services shield themselves accordingly from unhealthy, down
stream calls. The more services we have that do not properly handle the potential fail
ure of downstream calls, the more fragile our systems will be. This means you will
probably want to mandate as a minimum that each downstream service gets its own
connection pool, and you may even go as far as to say that each also uses a circuit
breaker.

---

## Governance Through Code

- Getting together and agreeing on how things can be done is a good idea. But spend
ing time making sure people are following these guidelines is less fun, as is placing a
burden on developers to implement all these standard things you expect each service
to do.

---

## Exemplars
Written documentation is good, and useful.Ideally, these should be real-world services you have that get things right, rather than
isolated services that are just implemented to be perfect examples. By ensuring your
exemplars are actually being used, you ensure that all the principles you have actually
make sense.

---

## Tailored Service Template

- Dropwizard and Karyon are two open source, JVM-based microcontainers. They
work in similar ways, pulling together a set of libraries to provide features like health
checking, serving HTTP, or exposing metrics.Of course, if you embraced multiple disparate technology stacks, you’d need a match
ing service template for each. This may be a way you subtly constrain language
choices in your teams, though. If the in-house service template supports only Java,
then people may be discouraged from picking alternative stacks if they have to do lots
more work themselves.The risk
of a service getting newly implemented fault tolerance wrong is high if it could
impact more of the system.

---

## Technical Debt

- We are often put in situations where we cannot follow through to the letter on our
technical vision. Often, we need to make a choice to cut a few corners to get some
urgent features out.When we accrue technical debt, just like debt in the
real world it has an ongoing cost, and is something we want to pay down.
The architect’s job is to look at the bigger picture, and understand this balance. Hav
ing some view as to the level of debt, and where to get involved, is important.
Depending on your organization, you might be able to provide gentle guidance, but
have the teams themselves decide how to track and pay down the debt.

---

## Exception Handling

- So our principles and practices guide how our systems should be built. But what hap
pens when our system deviates from this? Sometimes we make a decision that is just
an exception to the rule. In these cases, it might be worth capturing such a decision in
a log somewhere for future reference. If enough exceptions are found, it may eventu
ally make sense to change the principle or practice to reflect a new understanding of
the world.

---

## Governance and Leading from the Center

- Governance ensures that enterprise objectives are achieved by evaluating stakeholder
needs, conditions and options; setting direction through prioritisation and decision
making; and monitoring performance, compliance and progress against agreed-on
direction and objectives.