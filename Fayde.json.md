The following is the basic structure for a fayde.json configuration file.

```
{
    "libs": {
        ...
    },
    "themes": {
        ...
    },
    "debug": {
        ...
    }
}
```

## libs
This area is used to configure the loading of libraries.  The object is a key-value object where the key represents the library name and the value an object configuring the load.  This configuration will directly affect how XAML is loaded.

#### Example usage
```
<Application
    xmlns:controls="lib://Fayde.Controls">
    <controls:TabControl>
    </controls:TabControl>
</Application>
```

#### Example library definition
```
    "libs": {
        "Fayde.Controls": {
            "path": "lib/Fayde.Controls/Fayde.Controls",
            "exports": "Fayde.Controls",
            "deps": [],
        }
    }
```

#### Specification

`path: string` - This is the app relative path to the library.  Fayde uses [requirejs](http://requirejs.org/) to asynchronously load libraries.  NOTE: Typically, the `.js` file extension is not specified.

`exports: string` - If the library does not conform to AMD spec, this is a way to export the root module.

`deps: string[]` - This is a way of specifying dependencies for this library to properly load.

## `themes`

## `debug`