## Registering Middleware

### `middleware.add(key, middleware, options)`

The `middleware.add()` method allows you to add a middleware to the middleware stack.

```javascript
container.middleware.add(key, middleware, options);
```

Arguments:

- `key`: Unique key for the new middleware, which should match the service name.
- `middleware`: Callback function with the signature `(next, context, args) => {}`
    - `next()`: Function that accepts args as a parameter, and is responsible for calling the next middleware in the
      stack, and return the result of calling the next middleware.
    - `context`: `{ serviceName: string, methodName: string, container: Container }`
    - `args`: The parameters array passed to the operation performed by the called method or function.
- `options`: `{ priority: number, name: string }`

> See the [Middleware API](#middleware-api-container-middleware) for more details.

The most basic example of a middleware, without any modifications, is as follows:

```javascript
container.middleware.add('Service', (next, context, args) => {
  return next(args);
});
```

> The `next()` function receives the arguments from the middleware. You can modify these arguments before calling the
> next middleware if needed.
>
> Internally, if the `next()` function is called with empty arguments, it will use the default arguments from the
> service method instead.

> See
> [**Service Middleware Considerations**](https://github.com/fdosruiz/packetjs/wiki/Service-Middleware-Considerations)
> for more information about using the container inside a middleware.

### `middleware.addGlobal(middleware, options)`

Global middleware are similar to service middleware, but they are applied to all the services in the container.

![js-global-middleware.png](https://raw.githubusercontent.com/fdosruiz/packetjs/main/resources/global-middleware.png)

The signature of `addGlobal()` method is similar to `add()` method, without the `key` parameter:

```javascript
container.middleware.addGlobal(middleware, options);
```

> See the [Middleware API](#middleware-api-container-middleware) for more details.

The most basic example of a global middleware, without any modifications, is as follows:

```javascript
container.middleware.addGlobal((next, context, args) => {
  return next(args);
});
```

> Global middleware, which have higher priority than service middleware, are always executed first.

> See
> [**Global Middleware Considerations**](https://github.com/fdosruiz/packetjs/wiki/Global-Middleware-Considerations) for
> more information about using the container inside a global middleware.
