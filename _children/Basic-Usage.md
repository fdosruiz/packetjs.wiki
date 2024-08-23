## Basic usage

Register a service:

```javascript
// file container.config.ts (js or ts) 
import { Container } from 'packetjs-di';

const container = new Container();

container.add('Service', () => {
  return new SomeService();
});

export default container;
```

Get the service in the application:

```javascript
import container from 'container.config';

const service = container.get('Service'); // Instantiate the service
```

With typescript:

```typescript
import container from 'container.config';
import { Service } from "./@types";

const service = container.get<Service>('Service');
```

> Generic types are supported. This allows you to use the `get()` method with your own types. For more information,
> see the [Typescript](#typescript) section.
