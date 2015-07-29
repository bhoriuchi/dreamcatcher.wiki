# Pagination
---
dreamcatcher uses [bookshelf-pagemaker](https://github.com/bhoriuchi/bookshelf-pagemaker) to produce paginated results in the GET method for a resource (does not paginate requests for a single resource). Currently there are three paginations supported; [jQuery Datatables](https://www.datatables.net/manual/server-side), pagemaker, and custom

##### Client Side
---
On the client side you can request pagination by providing an ***Accept-Pagination*** header with either **datatables**, **pagemaker**, or **paginate** as its value

