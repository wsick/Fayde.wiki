### Application.Theme -> Application.ThemeName
ThemeName replaced Theme.  This introduces a different system for loading styles.  This theme name is application-wide and will affect how libraries are loaded.  The core Fayde controls will load from lib/Fayde/<theme name>.theme.xml.  Any libraries will load their implicit styles from lib/<library>/<theme name>.theme.xml.

### main.js
The main.js file was removed opting for a [requirejs configuration](http://requirejs.org/docs/api.html#config) inside default.html.