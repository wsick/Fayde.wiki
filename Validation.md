## IDataErrorInfo

```
module Fayde.Data {
    export interface IDataErrorInfo {
        Error: string;
        GetError(propertyName: string): string;
    }
}
```

`Error` returns a single error message for the entire object; whereas, `GetError` allows the object to return an error message for a specific property.  Typically, `GetError` is implemented using a `Map`.  Use [```INotifyDataErrorInfo```](#INotifyDataErrorInfo) for more extensive error reporting.

### Usage

To use, bind a control property to a property whose owning object implements `IDataErrorInfo`.  Then, set `ValidatesOnDataErrors` to `true`. Example: `{Binding SomeProperty, ValidatesOnDataErrors=true}`

## INotifyDataErrorInfo