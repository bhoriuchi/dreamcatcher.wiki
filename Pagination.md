# Pagination
---
dreamcatcher uses [bookshelf-pagemaker](https://github.com/bhoriuchi/bookshelf-pagemaker) to produce paginated results in the GET method for a resource (does not paginate requests for a single resource). Currently there are three paginations supported; [jQuery Datatables](https://www.datatables.net/manual/server-side), pagemaker, and custom

##### Client Side
---
On the client side you can request pagination by providing an ***Accept-Pagination*** header with either **datatables**, **pagemaker**, or **paginate** as its value

##### Example
```bash
$ curl -s -H 'accept-pagination: pagemaker' 127.0.0.1:8080/api/survivors | json
```
or

```js
"ajax": {
  "url": "http://127.0.0.1:8080/api/survivors",
  "type": "GET",
  "headers": {
    "Accept": "application/json",
    "Accept-Pagination": "datatables"
  }
}
```

#### Custom Pagination
---
Custom pagination requires the "paginate" option in the rest config in combination with the ***"Accept-Pagination: paginate"*** header. The value of paginate should be a [bookshelf-pagemaker](https://github.com/bhoriuchi/bookshelf-pagemaker) pagination configuration

##### Example of rest config
```js
var config = {
  "client": "mysql",
  "connection": {
    "host": "127.0.0.1",
    "user": "db",
    "password": "password",
    "database": "test",
    "charset": "utf8"
  },
  rest: {
    paginate: require('./custom-paginate'),
    basePath: '/api',
    versions: ['0.1.0', '0.1.1'],
    port: 8080
  }
};
```

##### ./custom-paginate.js
```js
module.exports = {
  "style": {
    "type": "offset"
  },
  "data": {
    "show": true,
    "field": "records"
  },
  "pageSize": {
    "show": false,
    "field": "limit",
    "defaultValue": 10,
    "maximum": 1000,
    "param": "limit"
  },
  "offset": {
    "show": false,
    "field": "offset",
    "defaultValue": 0,
    "param": "offset"
  },
  "page": {
    "show": false,
    "field": "currentPage",
    "defaultValue": 1,
    "param": "page"
  },
  "pageCount": {
    "show": false,
    "field": "totalPages"
  },
  "count": {
    "show": true,
    "field": "totalRecords"
  },
  "filteredCount": {
    "show": true,
    "field": "totalFiltered"
  },
  "previous": {
    "show": true,
    "field": "previous"
  },
  "next": {
    "show": true,
    "field": "next"
  },
  "search": {
    "enabled": true,
    "param": "search",
    "regexParam": "regex",
    "complex": false
  },
  "order": {
    "enabled": true,
    "param": "sort",
    "defaultDirection": "asc",
    "complex": false
  },
  "complex": {
    "enabled": false,
    "param": "columns",
    "fieldName": "data",
    "searchable": "searchable",
    "orderable": "orderable",
    "search": {
      "key": "search",
      "value": "value",
      "regex": "regex"
    },
    "order": {
      "key": "order",
      "field": "column",
      "direction": "dir"
    }
  }
};
```

##### Request
##### Example
```bash
$ curl -s -H 'accept-pagination: paginate' 127.0.0.1:8080/api/survivors | json
```
or

```js
"ajax": {
  "url": "http://127.0.0.1:8080/api/survivors",
  "type": "GET",
  "headers": {
    "Accept": "application/json",
    "Accept-Pagination": "paginate"
  }
}
```

