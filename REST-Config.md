# Rest Config
---
The configuration object can contain a rest key who's value contains options for setting up the REST server. All settings are optional and will default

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
    <td>Appends an 's' to the model name in the resource path. This is useful when defining models with singular names</td>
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



  <!-- START  -->
  <tr>
    <td colspan=2><b></b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i></i></td>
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
  <!-- END  -->



  <!-- START  -->
  <tr>
    <td colspan=2><b></b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i></i></td>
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
  <!-- END  -->



  <!-- START  -->
  <tr>
    <td colspan=2><b></b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i></i></td>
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
  <!-- END  -->



  <!-- START  -->
  <tr>
    <td colspan=2><b></b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i></i></td>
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
  <!-- END  -->



  <!-- START  -->
  <tr>
    <td colspan=2><b></b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i></i></td>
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
  <!-- END  -->


  <!-- START  -->
  <tr>
    <td colspan=2><b></b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i></i></td>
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
  <!-- END  -->

</table>
