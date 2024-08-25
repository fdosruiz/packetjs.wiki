## Middleware

The concept of middleware remains similar to other frameworks like Express, but it is adapted to intercept and modify
the requests and responses of each of the container's services, instead of handling HTTP requests.

![js-service-middleware.png](https://raw.githubusercontent.com/fdosruiz/packetjs/main/resources/service-middleware.png)

### **Middleware Stack**

The middleware stack is a chain of functions that execute in sequence when an operation is performed on a particular
service.

Each middleware can modify the request, perform additional operations and/or modify the response.

### **`next` Function**

The `next` function is used to pass control to the next middleware in the chain and execute the underlying operation.

`next` returns the response, which can be synchronous or a promise, and which resolves with the result of the operation
or rejects with an error.

### **Interception and Modification**

The middleware can intercept the request before it is sent to the service, modify the request parameters, add additional
logic and manipulate the response after it is received.

> The middleware only intercept calls to methods or functions of previously instantiated services. But, they do not
> intercept service instantiation.
>
> The middleware with a higher priority value runs first. Conversely, if you need to create a middleware that runs
> closer to the service execution, assign it a lower priority value. Note that the priority value must be an integer.
> Negative values are also allowed.
