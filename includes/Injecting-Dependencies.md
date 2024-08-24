## Injecting Dependencies

This is the most common way to manage multiple dependencies. For instance, we'll create a service that depends on the
database and dao service.

The callback function will be passed the container and the properties: `{ container, props }`. These provide access to
any service declared in the container and retrieve configuration or project properties.

```javascript
// Configuring some service, which depends on the dao
container.add('Service', ({ container }) => {
  return new Service(container.get('dao'));
});

// Configuring the dao service, which depends on the db
container.add('dao', ({ container }) => {
  return new dao(container.get('db'));
});

// Configuring the database, which depends on the properties
container.add('db', ({ props }) => {
  return new someDatabase(
    process.env.USER,
    process.env.PASS,
    props.someConfigurationProperty
  );
});
```

> Note that with dependency injection container, the registration order for each service is irrelevant. Each registered
> service is called on demand when the main service is invoked.

Below is an example of how to use the container:

```javascript
// Instantiate each dependency on demand. Lazy instantiation.
const foo = container.get('Service').getBar(id);
// Or like this
const foo = container.getAll().Service().getBar(id);
```

In the preceding snippet, the `Service` has a single dependency. However, you can inject as many as needed:

```javascript
// Configuring a service which depends on many services
container.add('Service', ({ container }) => {
  const service1 = container.get('Service1');
  const service2 = container.get('Service2');
  const service3 = container.get('Service3');
  return new Service(service1, service2, service3);
});
```
