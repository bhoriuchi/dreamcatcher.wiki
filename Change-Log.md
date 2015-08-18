# Change Log
***
* **08/18/2015**
  * support for passport.js authentication. see updated wiki
  * support for query string params view, fields, search, maxDepth, and version
* **07/28/2015**
  * Added handler override for each method
  * Added service path option
  * Added a pluralize override on each model so that if you create an endpoint that is not a resource, you can remove the appended s from the path while still pluralizing your resources
  * change pagination from being an additional string appended to the accept header to using an accept-pagination header
  * added the corsHeader option in the rest config to allow additional headers when using CORS which normally locks down the allowed headers
  * added a whitelist authentication function
  * published version **0.1.2** to npm
* **07/28/2015**
  * Added pagination support using bookshelf-pagemaker
  * Added API versioning support via Accept-Version header as documented in restify.js
  * Reorganized the project code to be more readable
  * bugfixes
  * modified example to show multi-version api support
  * published version **0.1.1** to npm
* **07/18/2015**
  * completed initial CRUD functions
  * published version **0.1.0** to npm