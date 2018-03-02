<h1>NaTron</h1>

NaTron is a web driven geo-database application holding and managing ecological data collection for the Natural History museum of Trondheim at NTNU-VM. <a href="https://natron.vm.ntnu.no/datacollection/" target="application">https://natron.vm.ntnu.no/datacollection/</a>.

<h2>Plattform and program installation</h2>
  <h3>Database server</h3>Ubuntu 16.04.3 LTS (GNU/Linux 4.4.0-101-generic x86_64)
    <h4>Postgresql (9.6.4, server 9.5.10)</h4> <a href="https://www.postgresql.org/" target="natron_doc">https://www.postgresql.org/</a>
    <h4>Extensions</h4>
      <ul>
          <li>postgis 2.2.2 <a href="http://postgis.net/">http://postgis.net/</a>. Enables geographical and geometrical process in SQL.</li>
          <li>plpythonu <a href="https://www.postgresql.org/docs/9.1/static/plpython.html">https://www.postgresql.org/docs/9.1/static/plpython.html</a>. Enables procedural programming in python language.</li>
          <li>plpgsql 1.0. Enables procedural programming in PL/pgSQL language.</li>
          <li>uuid-ossp 1.0. Enables uuid generator</li>
          <li>mgrs 1.3.5 <a href="https://pypi.python.org/pypi/mgrs">https://pypi.python.org/pypi/mgrs</a>. Enables geographical coordinate convertion between metric and geodesic, the program requires plpythonu installation</li>
          <li>dblink <a href="https://www.postgresql.org/docs/10/static/dblink.html">https://www.postgresql.org/docs/10/static/dblink.html</a>. enables database connectivity across palttform.</li>
          <li>tablefunc <a href="https://www.postgresql.org/docs/9.5/static/tablefunc.html">https://www.postgresql.org/docs/9.5/static/tablefunc.html</a>. enables cross/pivot table function.</li> 
      </ul>
      <h4>NaTron trigger functions</h4>
      <ul>
          <li>consolidate_data. PL/pgSQL procedural function which is triggered at record edition, the function processes and ensures data quality through editing rules. The function invokes procedural functions deployed in plpython.</li>
      </ul>
      <h4>Natron functions</h4>
      <ul>
          <li>natron_get_geodesic. python procedural function converting metric geographical coordinates (mgrs, utm) to geodesic coordinates as latitude and longitude decimal.</li>
          <li>natron_get_mgrs. python procedural function converting geodesic coordinates as latitude and longitude decimal to the metric mgrs coordinates.</li>
          <li>natron_get_mgrs_from_utm. python procedural function converting utm coordinates to mgrs coordinates.</li>
          <li>natron_get_verbatim_coordinate_system. python procedural function determining the coordinate based on a well known gps format. supported format are mgrs, utm and geodesic.</li>
          <li>median. PL/pgSQL functional aggregate that calculate the median.</li>
          <li>natron_make_pivotcode. PL/pgSQL procedural function which Returns a cross/pivot table sql string.</li>
      </ul>
  <h3>Application server</h3> Windows server 2016 64-bit operating system  
      <ul>
          <li>IIS 10 <a href="https://technet.microsoft.com/en-us/library/hh831475(v=ws.11).aspx">https://technet.microsoft.com/en-us/library/hh831475(v=ws.11).aspx</a>. Enables internet service.</li>
          <li>.NET 4.5 is provided width Windows 10 and Windows server 16. Enables HTML iteration and procedural function on client side.</li>
          <li>MSSQL 2016 express edition <a href="https://www.microsoft.com/en-us/download/details.aspx?id=54284">https://www.microsoft.com/en-us/download/details.aspx?id=54284</a>. Enables and manage the ASPNET.mdf database user account.</li>
          <li>ODBC <a href="https://odbc.postgresql.org/">https://odbc.postgresql.org/</a>. Enables database access on postgresql.</li>
          <li>Npgsql <a href="http://www.npgsql.org/doc/connection-string-parameters.html">http://www.npgsql.org/doc/connection-string-parameters.html</a>. Enables procedural SQL for postgresql database on a .NET 4.5 plattform.</li>
          <li>Google map api <a href="https://developers.google.com/maps/">https://developers.google.com/maps/</a>. Enables client mapping and simple geometry process on a web page.</li>
      </ul>
<h2>Programming languages</h2>
    <ul>
      <li>VB.NET</li>
      <li>Asp.NET</li>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
      <li>Python</li>
      <li>SQL</li>
      <li>PL/pgSQL</li>
    </ul>
<h2>Development</h2>
    <ul><li>pgAdmin 4</li>
    <li>Visual Studio 15</li></ul>
<h2>Database</h2>
<h3>Model and architecture</h3>
See <a href="https://natron.vm.ntnu.no/DataCollection/dbDocumentation/rdbms/">https://natron.vm.ntnu.no/DataCollection/dbDocumentation/rdbms/</a> for interactive database diagram.
<h2>Application</h2>
<h3>Scoping</h3>