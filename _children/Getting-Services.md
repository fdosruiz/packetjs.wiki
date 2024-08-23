## Getting services

### `get(key, options)`

The usual way to get a service is using the `get(key)` method:

```javascript
const service = container.get('Service');
```

- `options`: `{ proxyMiddleware: boolean }`. See the [Container API](#container-api) for more details.

> This instantiates the service only the first time, and returns the same instance for each subsequent call.
> `Singleton` option is enabled by default in the registration `add()` method.

### `getAll(options)`

The `getAll()` method returns an object with all the services registered in the container:

```javascript
const services = container.getAll();
```

- `options`: `{ proxyMiddleware: boolean }`. See the [Container API](#container-api) for more details.

> `getAll()` does not instantiate any of the services. It only returns a callback function for each service that will
> make the service instance when called.

Then, with this object, we can apply different techniques to get each service:

**Destructuring**

```javascript
const { Service1, Service2 } = container.getAll();

const instance1 = Service1(); // Make the instance of the Service1. 
const instance2 = Service2(); // Make the instance of the Service2.
```

**Method chaining**

```javascript
// Instantiate Service1 and Service2.
const instance1 = container.getAll().Service1();
const instance2 = container.getAll().Service2();
```

**Global variable**

```javascript
const services = container.getAll();

const instance1 = services.Service1(); // Instantiate the Service1.
const instance2 = services.Service2(); // Instantiate the Service2.
```

### `getFactory(key, options)`

If you need a factory for the registered services, you can use the `getFactory` method, which always returns a different
instance of the service:

```javascript
const instance1 = container.getFactory('Service');
const instance2 = container.getFactory('Service');
// instance1 !== instance2
```

- `options`: `{ proxyMiddleware: boolean }`. See the [Container API](#container-api) for more details.

Instead, with `get()` method, with the default `singleton` option enabled:

```javascript
const instance1 = container.get('Service');
const instance2 = container.get('Service');
// instance1 === instance2
```
