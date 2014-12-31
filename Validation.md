## IDataErrorInfo

```
module Fayde.Data {
    export interface IDataErrorInfo {
        Error: string;
        GetError(propertyName: string): string;
    }
}
```

NOTE: This interface is incompatible with Silverlight.  Fayde uses `GetError` instead of `public string this[string propertyName] { ... }`.

`Error` returns a single error message for the entire object; whereas, `GetError` allows the object to return an error message for a specific property.  Typically, `GetError` is implemented using a `Map`.  Use [```INotifyDataErrorInfo```](#inotifydataerrorinfo) for more extensive error reporting.

### Usage

To use, bind a control property to a property whose owning object implements `IDataErrorInfo`.  Then, set `ValidatesOnDataErrors` to `true`.  

See the testsite [demo](https://github.com/BSick7/Fayde/blob/master/testsite/Validation/dataerrorinfo.fap) for an example.

### Notes

`ValidatesOnExceptions` and `ValidatesOnDataErrors` can be used at the same time; however, exceptions will silence data error reporting.

All errors for a particular `Control` is maintained through an attached property `Validation.Errors`.  This provides a source of error reporting.  

`FrameworkElement.BindingValidationError` event is raised each time a validation error is added or removed.  This can be used to customize error reporting different from `Validation.Errors`.

## INotifyDataErrorInfo