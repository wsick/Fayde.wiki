A yeoman generator exists to aid the process of creating libraries.  We will walk through the process for installing [`generator-fayde-library`](https://github.com/wsick/generator-fayde-library).

### Prerequisites

- [NodeJS](http://nodejs.org/)
- [Yeoman](http://yeoman.io/learning/index.html)

### Using

```
# Install yeoman generator
$ npm install -g generator-fayde-library

# Run generator
$ yo fayde-library
```

Once questions are answered, generator will create a scaffold.  This scaffold provides build tools as well as a blueprint for theming and including other libraries.

### Exposing a control

In a basic library, expose Controls through Typescript module syntax.  The following example assumes the module namespace for the library to be `ControlsLibrary`.

```
module ControlsLibrary {
    export class FancyControl extends Fayde.Controls.Control {
    }
}
```