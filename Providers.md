The user interface makes heavy use of React's [contexts](https://react.dev/reference/react/createContext#provider). The linked documentation provides good reference material however as a general overview, these contexts provide child components with access to shared data. This is useful as it allows for data to be shared between multiple plots.

The user interface exposes multiple providers, which expose contexts used for various functions:
* [Context Menu Provider](https://github.com/ukaea/viz-annotation/wiki/Context-Menu-Provider)
* Tooling Provider