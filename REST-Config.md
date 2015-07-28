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
