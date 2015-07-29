# Rest Config
---
The configuration object can contain a rest key who's value contains options for setting up the REST server. All settings are optional and will default to system provided values if necessary

<table>

  <!-- START port -->
  <tr>
    <td colspan=2><b>port</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Port that the REST server will listen on</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>integer</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>8080</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  port: 80
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END port -->

  <!-- START basePath -->
  <tr>
    <td colspan=2><b>basePath</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>A path to add after the server URI and before the resource path</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>String</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  basePath: '/api'
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END basePath -->


  <!-- START versions -->
  <tr>
    <td colspan=2><b>versions</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Allowed API versions</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>String[]</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>The first API version found in the schemas passed to getRoutes or ['0.1.0'] if a schema object was passed</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  versions: ['0.1.9', '0.2.0']
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END versions -->


  <!-- START paginate -->
  <tr>
    <td colspan=2><b>paginate</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>A custom pagination configuration that conforms to bookshelf-pagemaker</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Object</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>Reference bookshelf-pagemaker documentation</td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END paginate -->



  <!-- START postUpdate -->
  <tr>
    <td colspan=2><b>postUpdate</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Allows the POST method to update existing resources</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Boolean</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>false</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  postUpdate: true
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END postUpdate -->



  <!-- START pluralize -->
  <tr>
    <td colspan=2><b>pluralize</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Appends an 's' to the model name in the resource path. This is useful when defining models with singular names. This can be overridden per endpoint using the pluralize field in the _rest field of the schema object</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Boolean</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  pluralize: false
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END pluralize -->



  <!-- START server -->
  <tr>
    <td colspan=2><b>server</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Server configuration that will be passed to restify's <a href="http://mcavage.me/node-restify/#creating-a-server" target="_blank">createServer</a> method</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Object</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>{}</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  server: {
    version: '0.1.0',
    name: 'MyRESTWebService',
    formatters: {
      'application/json+custom': function(req, res, body) {
        return JSON.stringify(body);
      }
    }
  }
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END server -->



  <!-- START queryParser -->
  <tr>
    <td colspan=2><b>queryParser</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td><a href="http://mcavage.me/node-restify/#bundled-plugins" target="_blank">restify</a> queryParser options</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Object</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  queryParser: {
    mapParams: false
  }
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END queryParser -->


  <!-- START dateParser -->
  <tr>
    <td colspan=2><b>dateParser</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td><a href="http://mcavage.me/node-restify/#bundled-plugins" target="_blank">restify</a> dateParser options for clock skew</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Integer</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  dateParser: 60
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END dateParser -->

  <!-- START bodyParser -->
  <tr>
    <td colspan=2><b>bodyParser</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td><a href="http://mcavage.me/node-restify/#bundled-plugins" target="_blank">restify</a> bodyParser options</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Object</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  bodyParser: {
    maxBodySize: 0,
    mapParams: true,
    mapFiles: false,
    overrideParams: false,
    multipartHandler: function(part) {
        part.on('data', function(data) {
          /* do something with the multipart data */
        });
    },
    multipartFileHandler: function(part) {
        part.on('data', function(data) {
          /* do something with the multipart file data */
        });
    },
    keepExtensions: false,
    uploadDir: os.tmpdir(),
    multiples: true
 }
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END bodyParser -->



  <!-- START cors -->
  <tr>
    <td colspan=2><b>cors</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>CORS configuration. An empty object will allow unrestricted cross-domain access</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Object</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  cors: {
    origins: ['https://foo.com', 'http://bar.com', 'http://baz.com:8081'],   // defaults to ['*']
    credentials: true,                 // defaults to false
    headers: ['x-foo']                 // sets expose-headers
  }
}
</pre>
or
<pre>
rest: {
  cors: {}  // unrestricted access
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END cors -->




  <!-- START corsHeaders -->
  <tr>
    <td colspan=2><b>corsHeaders</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Headers to allow when enabling CORS. By default "authorization" and "accept-pagination" are allowed in addition to the standard headers allowed by restify</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>String[]</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  corsHeaders: ['x-foo-header', 'accept-foo']
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END corsHeaders -->




  <!-- START throttle -->
  <tr>
    <td colspan=2><b>throttle</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Limit connections</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>Object</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
rest: {
  throttle: {
    burst: 100,
    rate: 50,
    ip: true,
    overrides: {
      '192.168.1.1': {
        rate: 0,        // unlimited
        burst: 0
      }
    }
  }
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END throttle -->



  <!-- START use -->
  <tr>
    <td colspan=2><b>use</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Custom middleware</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>function[]</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td></td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END use -->

</table>
