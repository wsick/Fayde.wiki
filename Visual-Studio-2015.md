NOTE: After installing Visual Studio 2015, you may find that running `npm install` will crash due to msbuild.  If this happens, then use the following command line argument to assist building.
```
# You can use substitute 2010, 2012, 2013, or 2015 here
$ npm install --msvs_version=2012
```