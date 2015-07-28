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

##### Allowed Versions
---
Schema versions can be restricted by specifying an array of allowed versions in the versions parameter of the [rest configuration](https://github.com/bhoriuchi/dreamcatcher/wiki/REST-Config). ***Omitting the versions parameter will allow access to all versions in the schema object array***
```js
rest: {
  versions: ['0.1.9', '0.2.0']
}
```

## Client Side
---
dreamcatcher uses the ***Accept-Version*** header to specify which version of the API to use as this is the only method currently built into restify
```bash
$ curl -s -H 'accept-version: 0.1.9' 127.0.0.1:8080/api/survivors | json
```
or

```js
"ajax": {
  "url": "http://127.0.0.1:8080/api/survivors",
  "type": "GET",
  "headers": {
    "Accept": "application/json",
    "Accept-Version": "0.1.9"
  }
}
```
