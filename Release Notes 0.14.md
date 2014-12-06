The core runtime API has moved into [nullstone](https://github.com/bsick7/nullstone).  This includes type management, type annotations, `IEnumerable`, `IEnumerator`, `Uri`, and `Event`.

### Type Management

* Created better system for managing libraries and types.  See [ITypeManager](https://github.com/BSick7/nullstone/blob/master/dist/nullstone.d.ts#L215-L224) interface for more details.

* `Fayde.RegisterTypeInterfaces` --> `nullstone.addTypeInterfaces`

* Library namespace declaration (XAML) has changed. Instead of `xmlns:controls="lib:Fayde.Controls"`, use `xmlns:controls="lib://Fayde.Controls"`.

### Event

* `MulticastEvent<T extends EventArgs>` becomes `nullstone.Event<T extends nullstone.IEventArgs>`.  This allows powerful creation of event args.

* As a result of the `Event` migration, the following methods have changed
    * `Subscribe` --> `on`
    * `Unsubscribe` --> `off`
    * `Raise` --> `raise`
    * `RaiseAsync` --> `raiseAsync`