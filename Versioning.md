# Versioning
---
dreamcatcher allows you to serve up multiple versions of your API as well as remove access. Since [restify](http://mcavage.me/node-restify/) is used to provide a RESTful API, the Accept-Version header must be supplied by the client to select the API version otherwise the order in which paths have been specified in the schema will be used.

## Server Side
---
dreamcatcher is capable of ingesting a [schema definition](https://github.com/bhoriuchi/dreamcatcher/wiki/Define-Schema), but it is recommended that you create an array of schema version objects even if you only have a single version.

##### Schema Version Object
---
A schema version object is simply an object containing a [schema definition](https://github.com/bhoriuchi/dreamcatcher/wiki/Define-Schema) and a version identifier for that schema
##### Example
```js
// for brevity the schema object has been abbreviated
var schemaVersion1 = {
  schema: {...},
  version: '0.1.1'
}
var schemaVersion2 = {
  schema: {...},
  version: '0.1.2'
}

var schemas = [schemaVersion1, schemaVersion2];
```