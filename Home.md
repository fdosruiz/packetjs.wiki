# Packet.js DI Wiki

Welcome to the **Packet.js** wiki! This space serves as a comprehensive guide to understanding, using, and contributing
to the Packet.js project. Here, you’ll find all the necessary information to get the most out of this library, from
basic setup to advanced usage.

### Overview

**Packet.js** is a powerful JavaScript library designed to simplify the handling of libraries in your applications. It
provides a robust set of tools for processing, analyzing, and constructing packets, making it ideal for both educational
purposes and real-world application development.

### Table of Contents

### 1. Getting Started

- [Introduction][Introduction]
- [Installation][Installation]
- [Importing][Importing]
- [Basic Usage][Basic Usage]
- [Global Container][Global Container]

### 2. Core Concepts

- [Registering Services][Registering Services]
- [Getting Services][Getting Services]
  - [`get(key, options)`][Getting Services Get]
  - [`getAll(options)`][Getting Services GetAll]
  - [`getFactory(key, options)`][Getting Services GetFactory]
- [Adding Properties][Adding Properties]
- [Injecting Dependencies][Injecting Dependencies]

### 3. Middleware

- [Middleware][Middleware]
  - [Middleware Stack][Middleware Stack]
  - [Next Function][Middleware Next Function]
  - [Interception and Modification][Middleware Interception and Modification]
- [Registering Middleware][Registering Middleware]
  - [`middleware.add(key, middleware, options)`][Registering Middleware Add]
  - [`middleware.addGlobal(middleware, options)`][Registering Middleware AddGlobal]


### 4. Caching and Memoization

- [Caching/Memoization][Caching-Memoization]
  - [Caching All Methods][Caching All Methods]
  - [Caching Only For Specific Methods][Caching Only For Specific Methods]
  - [Caching All Methods Except Specific Ones][Caching All Methods Except Specific Ones]
  - [No Caching][No Caching]

### 5. Typescript

- [Typescript][Typescript]
  - [`get<T>(key, options)`][Typescript Get]
  - [`getFactory<T>(key, options)`][Typescript GetFactory]
  - [`getAll<T>(options)`][Typescript GetAll]
  - [`getProps<T>()`][Typescript GetProps]

### 6. Considerations

- [Considerations][Considerations]

### 7. API Reference

- [API Reference][API-Reference]
  - [Container API][Container API]
  - [Middleware API][Middleware API]

### 8. Examples and Use Cases

- [Middleware Example Using Axios][Middleware-Example-Using-Axios]
- [Practical examples of how to use Packet.js in various scenarios][Practical-Examples]

### 9. Contributing

We welcome contributions from the community! Whether it's reporting a bug, suggesting a feature, or contributing code,
your involvement is key to making Packet.js better. Please check out this section for more details.

- [Contributing][Contributing]

### 10. Support

If you encounter any issues or bugs while using `packetjs`, or if you have any feature requests, please feel free to
open an issue in our GitHub repository. You can report issues, track progress, and engage in discussions with the
community via the following link:

- [Submit an Issue][Submit-an-Issue]

### 11. FAQ

If you have any questions or need further assistance, feel free to reach out via the discussion board.

- [Discussion Board][Discussion-Board]

### 12. License

- [MIT License][License]

[Home]: https://github.com/fdosruiz/packetjs/wiki/Home
[Introduction]: https://github.com/fdosruiz/packetjs/wiki/Introduction
[Installation]: https://github.com/fdosruiz/packetjs/wiki/Installation
[Importing]: https://github.com/fdosruiz/packetjs/wiki/Importing
[Basic Usage]: https://github.com/fdosruiz/packetjs/wiki/Basic-Usage
[Global Container]: https://github.com/fdosruiz/packetjs/wiki/Global-Container
[Registering Services]: https://github.com/fdosruiz/packetjs/wiki/Registering-Services
[Getting Services]: https://github.com/fdosruiz/packetjs/wiki/Getting-Services
[Getting Services Get]: https://github.com/fdosruiz/packetjs/wiki/Getting-Services#getkey-options
[Getting Services GetAll]: https://github.com/fdosruiz/packetjs/wiki/Getting-Services#getalloptions
[Getting Services GetFactory]: https://github.com/fdosruiz/packetjs/wiki/Getting-Services#getfactorykey-options
[Adding Properties]: https://github.com/fdosruiz/packetjs/wiki/Adding-Properties
[Injecting Dependencies]: https://github.com/fdosruiz/packetjs/wiki/Injecting-Dependencies
[Middleware]: https://github.com/fdosruiz/packetjs/wiki/Middleware
[Middleware Stack]: https://github.com/fdosruiz/packetjs/wiki/Middleware#middleware-stack
[Middleware Next Function]: https://github.com/fdosruiz/packetjs/wiki/Middleware#next-function
[Middleware Interception and Modification]: https://github.com/fdosruiz/packetjs/wiki/Middleware#interception-and-modification
[Registering Middleware]: https://github.com/fdosruiz/packetjs/wiki/Registering-Middleware
[Registering Middleware Add]: https://github.com/fdosruiz/packetjs/wiki/Registering-Middleware#middlewareaddkey-middleware-options
[Registering Middleware AddGlobal]: https://github.com/fdosruiz/packetjs/wiki/Registering-Middleware#middlewareaddglobalmiddleware-options
[Typescript]: https://github.com/fdosruiz/packetjs/wiki/Typescript
[Typescript Get]: https://github.com/fdosruiz/packetjs/wiki/Typescript#gettkey-options
[Typescript GetFactory]: https://github.com/fdosruiz/packetjs/wiki/Typescript#getfactorytkey-options
[Typescript GetAll]: https://github.com/fdosruiz/packetjs/wiki/Typescript#getalltoptions
[Typescript GetProps]: https://github.com/fdosruiz/packetjs/wiki/Typescript#getpropst
[Caching-Memoization]: https://github.com/fdosruiz/packetjs/wiki/Caching-Memoization
[Caching All Methods]: https://github.com/fdosruiz/packetjs/wiki/Caching-Memoization#caching-all-methods
[Caching Only For Specific Methods]: https://github.com/fdosruiz/packetjs/wiki/Caching-Memoization#caching-only-for-specific-methods
[Caching All Methods Except Specific Ones]: https://github.com/fdosruiz/packetjs/wiki/Caching-Memoization#caching-all-methods-except-specific-ones
[No Caching]: https://github.com/fdosruiz/packetjs/wiki/Caching-Memoization#no-caching
[Considerations]: https://github.com/fdosruiz/packetjs/wiki/Considerations
[API-Reference]: https://github.com/fdosruiz/packetjs/wiki/API-Reference
[Container API]: https://github.com/fdosruiz/packetjs/wiki/API-Reference#container-api
[Middleware API]: https://github.com/fdosruiz/packetjs/wiki/API-Reference#middleware-api-containermiddleware
[Middleware-Example-Using-Axios]: https://github.com/fdosruiz/packetjs/wiki/Middleware-Example-Using-Axios
[Practical-Examples]: https://github.com/fdosruiz/packetjs/wiki/Practical-Examples
[Contributing]: https://github.com/fdosruiz/packetjs/blob/main/CONTRIBUTING.md
[Submit-an-Issue]: https://github.com/fdosruiz/packetjs/issues
[Discussion-Board]: https://github.com/fdosruiz/packetjs/discussions
[License]: https://github.com/fdosruiz/packetjs/blob/main/LICENSE

