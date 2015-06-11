There are slight differences between Silverlight/WPF and Fayde when declaring xml namespace prefixes.  Fayde embraces a simpler, cleaner pattern.  When trying to resolve types within a namespace, Fayde tries to resolve the library, then resolves the type within that library.  

### Defaults

The default namespaces for Fayde should be defined:
```xml
xmlns="http://schemas.wsick.com/fayde"
xmlns:x="http://schemas.wsick.com/fayde/x"
```

The default namespace contains 'Array` as well as types from the Fayde library.
The `x` namespace contains primitive types as well as some other primitives defined in the Fayde library.
- `String`
- `Number`
- `Double` (resolves to `Number`) - used for compatibility with Silverlight
- `Date`
- `RegExp`
- `Boolean`
- `Uri` - defined by Fayde


## Directory Resolut