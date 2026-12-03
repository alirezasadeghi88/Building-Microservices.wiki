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
