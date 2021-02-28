When using CiviCRM on a Windows Server you may face some DataTable-errors (Ajax). They are caused some very long querystrings (>2048 chars) that return a 404.

You can fix this by adding the following lines to your web.config:

 <system.webServer>
   <security>
      <requestFiltering>
        <requestLimits maxQueryString="8192" />
      </requestFiltering>
    </security>
  </system.webServer>
