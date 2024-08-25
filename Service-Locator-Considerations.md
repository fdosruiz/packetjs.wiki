### Service Locator considerations

It's important to mention that the `Service Locator` pattern can become an antipattern, depending on the design we adopt
in our application. This pattern can violate the Dependency Inversion principle if our classes depend on concrete
implementations instead of abstractions (interfaces). This can lead to a decrease in the flexibility, modularity of the
code and complicate the achievement of tests or unit tests. (simulation of mocks or stubs).

It is recommended to use dependencies injection to solve this problem. It is a better alternative because it makes
dependencies explicit, which facilitates the comprehension of the code, improves maintainability and simplifies tests.
This approach reinforces the transparency in the design, which results in more robust and decoupled systems.

> [Service locator pattern - Wikipedia](https://en.wikipedia.org/wiki/Service_locator_pattern)

#### Without Dependency Injection (Service Locator)

```typescript
class Request {
  public Fetch() {
    const fetchService = container.get('fetchService');
    return fetchService.get('/todos/1');
  }
}
```

**Issues**

- **Hidden dependency:** The dependency (`fetchService`) is not visible in the `Request` class signature, making the
  code less transparent.
- **Testing challenges:** For unit testing, you'd need to set up the service container in every test, adding complexity
  and reducing flexibility.
- **Increased coupling:** The `Request` class is coupled to the dependency container, which can make the code harder to
  maintain and evolve over time.

#### With Dependency Injection

```typescript
class Request {
  constructor(private fetchService: FetchService) {
  }

  public Fetch() {
    return this.fetchService.get('/todos/1');
  }
}
```

**Advantages**

- **Explicit dependency:** The `Request` class clearly states its dependency on `FetchService`, making the code easier
  to read and understand.
- **Easier testing:** For unit testing, you can simply inject a mock or stub of `FetchService` into the constructor
  without setting up a container.
- **Reduced coupling:** The `Request` class now directly depends on an abstraction (`FetchService`), reducing its
  coupling with the dependency container and making the code more modular.
