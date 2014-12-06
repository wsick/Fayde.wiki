The core runtime API has moved into [nullstone](https://github.com/bsick7/nullstone).  This includes type management, type annotations, `IEnumerable`, `IEnumerator`, `Uri`, and `Event`.

### Type Management

* Created better system for managing libraries and types.  See [ITypeManager](https://github.com/BSick7/nullstone/blob/0.2.6/dist/nullstone.d.ts#L215-L224).

* `Fayde.RegisterTypeInterfaces` --> `nullstone.addTypeInterfaces`

* There are 3 ways to declare XAML namespaces.
    * Directory - `xmlns:controls="Controls"`
        * Uses the directory to resolve using the tag name.
        * <controls:Sketch> resolves to Controls/Sketch.js
    * Basic - `xmlns:controls="lib://Fayde.Controls"`
        * Resolves the Fayde.Controls library using [fayde.json](https://github.com/BSick7/fayde/wiki/Fayde.json).
    * Full - `xmlns:controls="http://schemas.wsick.com/fayde/controls"`
        * Resolves in same way as Basic except the library has manually registered exposed types.
        * See [Full Library](how-to-create-a-full-library) on how to create a Full library.

### Event

* `MulticastEvent<T extends EventArgs>` becomes `nullstone.Event<T extends nullstone.IEventArgs>`.  This allows powerful creation of event args.

* As a result of the `Event` migration, the following methods have changed
    * `Subscribe` --> `on`
    * `Unsubscribe` --> `off`
    * `Raise` --> `raise`
    * `RaiseAsync` --> `raiseAsync`