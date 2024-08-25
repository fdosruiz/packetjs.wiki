## Registering services

The `add()` method allows you to register each service in the container.

```javascript
container.add(key, callback, options);
```

The most basic example is the following (Object-oriented programming):

```javascript
container.add('Service', () => new Service());
```

And, for example, with a **React** custom hook (Functional programming):

```javascript
container.add('useCustomHook', () => useCustomHook()); 
```

> Note that the service statement must be wrapped in a callback function, and in both cases, should return an instance
> of the class or the function.

> See [**React Considerations**](https://github.com/fdosruiz/packetjs/wiki/React-Hooks-Considerations) for more
> information about React hooks and singleton option.

By default, the singleton option is enabled. To disable it, use the `singleton` option:

```javascript
container.add('Service', () => new Service(), { singleton: false });
```

> This disables the singleton option for the service's `get()` method, and it is equivalent to using the `getFactory()`
> method instead.

Caching is disabled by default. To enable it, use the `cache` option:

```javascript
container.add('Service', () => new Service(), { cache: true });
```

> See more information for caching in the [Caching/Memoization](#caching-memoization) section

You can also protect the service statement from changes by using the `freeze` option:

```javascript
container.add('Service', () => new Service(), { freeze: true });
```

By default, the registered services are not protected. This means that if you declare the same service twice, the second
one will overwrite the first one.

```javascript
container.add('Service', () => new Service1());
container.add('Service', () => new Service2());

container.get('Service'); // new Service2() will be returned
```

> With the `freeze` option enabled, the service statement will be protected from changes, and the service cannot be
> modified. This is useful for services that you want to protect from any changes once they are set up.

> More details about the `add()` method can be found in the [Container API](#container-api)
