### Application.Theme -> Application.ThemeName
Instead of specifying a theme for Fayde, a ThemeName will be specified.  This theme will be used to find a theme for each library (including Fayde itself).  Fayde will look for the themes using the following convention: 'lib/(library)/(theme name).theme.xml'.

### main.js
The latest package will have main.js removed from the solution.  Instead, we will be using [RequireJS config](http://requirejs.org/docs/api.html#config) inside default.html.