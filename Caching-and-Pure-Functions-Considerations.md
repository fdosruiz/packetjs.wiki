### Caching and Pure functions considerations

It is important to note that functions meant for caching should always be pure. Meaning, given the same input
parameters, the functions will always return the same result.
[Pure functions - wikipedia](https://en.wikipedia.org/wiki/Pure_function)

Functions unsuitable for memoization are those that always return a different value for the same input parameter or have
side effects that cannot be captured by the memoization mechanism.
