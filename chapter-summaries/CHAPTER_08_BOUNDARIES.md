# Chapter 8 - Boundaries

## TL;DR

- Isolate third-party code behind your own interface, so its structure doesn't spread through your codebase.
- Treat external code as a liability. It can change or disappear.
- Test the boundary. Those tests protect you when the external code changes.

---

## The Boundary Problem

- Using an external API creates a boundary. Your code now depends on something you don't control.
- The interface, the features, or the whole library may change and break you.
- So don't depend on the third-party API directly.

## Wrap the External API

- Define an interface your application owns, and a wrapper class that implements it by calling the third party.
- The wrapper translates the API into your terms and your objects.
- Example: your code uses a `MapService` interface; `GoogleMapsAdapter` implements it.
- Switching providers means writing `BingMapsAdapter`. Your application code doesn't move.

## Learning Tests

- Learning a new API takes experimentation. Do it in tests.
- Write tests that exercise the API and confirm your understanding of its behavior.
- They're exploratory code that documents how the API actually works.
- Keep them once you're done. They become a safety net that catches breaking updates.

## Keep the Boundary Clean

- Your code should know as little as possible about the third party.
- Pass your domain objects in. The wrapper converts them to what the API wants.
- Convert the API's return values back into your objects before handing them on.
- Never pass a boundary object deeper into your code. That leaks the dependency and defeats the wrapper.
