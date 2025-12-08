# Chapter 8 - Boundaries

# TL;DR

- Isolate external code (third-party/vendor APIs) in wrapper classes to prevent coupling your entire codebase to their specific structure.

- Treat external code as a liability: it can change unexpectedly or be replaced.

- Write tests for the wrapper/boundary code to ensure correct usage and protect your system when the external code changes.

## The Boundary Principle

### Using Third-Party Code

When you use external code (like an API, library, or framework), you create a boundary. Your code depends on the external code, which is outside your control.

- Risk: The external code's interface, features, or existence may change, which could break your system.

- Mitigation: Write code that does not depend directly on the third-party API. Instead, create an interface that your application uses, and a wrapper class that implements that interface by calling the third-party API.

## Creating a Wrapper Layer

The wrapper class translates the external API into the terms and objects your application understands.

    Example: If using a map API, create a MapService interface your code uses. The GoogleMapsAdapter wrapper implements MapService and translates your calls to the specific Google Maps API calls.

    Benefit: If you need to switch to a different map provider (e.g., Bing Maps), you only need to write a new wrapper (BingMapsAdapter) that implements MapService. Your main application code remains untouched.

## Exploring and Learning Boundaries

### Learning the Third-Party API

Integrating a new third-party API often requires experimentation and learning its structure. This can be done effectively using learning tests.

- Learning Tests: Write tests that exercise the API and verify your understanding of its behavior.

- They are more than just unit tests; they are exploratory code that documents how the API works.

- Purpose: Once you understand the API, these tests should be moved into your wrapper/boundary implementation. They become a safety net, ensuring your wrapper is still working correctly even if the external API is updated.

## Clean Boundaries
### Using the Wrapper Effectively

Your code should know as little as possible about the third-party code.

- Pass and Return Internal Objects: The wrapper should handle the conversion. When calling the external API, you pass in your application's domain objects. The wrapper converts them to the API's required objects. It then converts the API's returned objects back into your internal objects before returning them to your application.

- Avoid Passing Boundary Objects: Do not pass the objects returned directly from the third-party API deeper into your code. This would expose the dependency and defeat the purpose of the wrapper.