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