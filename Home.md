<h1>NaTron</h1>

NaTron is a relational geo-database application holding and managing ecological data collections for the Department of Natural History, NTNU University Museum (NTNU-VM). <a href="https://natron.vm.ntnu.no/datacollection/" target="application">https://natron.vm.ntnu.no/datacollection/</a>.<br/>Procedural data exchange is established to share data with <a href="https://www.gbif.org/publisher/a8144f37-5ff7-4137-9400-94b5b2ea4ec4" target="_blank">GBIF</a> using <a href="https://www.gbif.org/ipt" target="_blank">IPT</a> service at <a href="https://gbif.vm.ntnu.no/ipt/" target="_blank">NTNU-VM's IPT</a>.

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
    <h4>Schemas</h4>
        Tables, views and functions are organised and structured into 7 shemas (data, eco, tel, geo, lib, temp and public). See <a href="https://natron.vm.ntnu.no/DataCollection/dbDocumentation/rdbms/">https://natron.vm.ntnu.no/DataCollection/dbDocumentation/rdbms/</a> for interactive database diagram.
        <h5>data</h5>
            This schema holdes the primary data tables and procedural functions that are proper to the data integrity and database functionality. See both <a href="#natron-trigger-functions">"NaTron trigger functions"</a> and <a href="#natron-functions">"Natron functions"</a>.
        <h5>eco</h5>
            This schema holdes the primary abiotic data tables related to a location. 
        <h5>tel</h5>
            This schema holdes the primary machin recorded data table related to an occurrence. 
        <h5>geo</h5>
            This schema holdes the secondary tables providing the primary data with geographical information. The geographical information comprehend both vectors (water cours, water body, catchment, administrative division, place names) and raster data (elevation at 25m2 and 1km2).
        <h5>lib</h5>
            This schema holdes the secondary/meta data tables providing and administrering the primary data with ontological and hierarchical register. 
        <h5>temp</h5>
            This schema is the database working schema for processing and manipulating data.
        <h5>public</h5>
            This schema holdes data tables and views that can be shared to the public as well as functions that are installed by the extensions.
    <h4>Views</h4>
    <ul>
        <li>event_view. the view renders data to serve the the GBIF data exchange as a DwC Archive format (events, occurrence extension and mof(measurement of facts) extension).</li>
        <li>identification_view. the view renders taxonomical identification data to be attached to the "occurrence_view"</li>
        <li>occurrence_view. the view renders data to serve the the GBIF data exchange as a simple DwC format or as an occurrence extension in a DwC Archive. the view depends on the identification_view.</li>
        <li>mof_extension_view. the view renders data to serve the GBIF data exchange as a DwC Archive format.</li>
        <li><a href="https://github.com/NTNU-VM/NaTron/blob/master/Recursive%20views:%20Administrative%20division%20names">recursive_administrative_view</a>. The view renders administrative division names in a hierarchical matter using parent key as a dependency to the primary key.</li>
        <li>recursive_artsnavnebasen_view. The view renders scientific names in a hierarchical matter using parent key as a dependency to the primary key.</li>
    </ul>
      <h4>NaTron trigger functions</h4>
      <ul>
          <li>consolidate_data. PL/pgSQL procedural function which is triggered at record edition, the function processes and ensures data quality through editing rules. The function invokes procedural functions deployed in plpython and in PL/pgSQL.</li>
      </ul>
      <h4>Natron functions</h4>
      <ul>
          <li>natron_get_geodesic. python procedural function converting metric geographical coordinates (mgrs, utm) to geodesic coordinates as latitude and longitude decimal.</li>
          <li>natron_get_mgrs. python procedural function converting geodesic coordinates as latitude and longitude decimal to the metric mgrs coordinates.</li>
          <li>natron_get_mgrs_from_utm. python procedural function converting utm coordinates to mgrs coordinates.</li>
          <li>natron_get_verbatim_coordinate_system. python procedural function determining the coordinate based on a well known gps format. supported format are mgrs, utm and geodesic.</li>
          <li><a href="https://github.com/NTNU-VM/NaTron/blob/master/fucntions:%20natron_get_degree_distance">natron_get_degree_distance</a>. PL/pgSQL procedural function converting a distance in meter to degree.</li>
          <li><a href="https://github.com/NTNU-VM/NaTron/blob/master/functions:%20natron_get_meter_distance">natron_get_meter_distance</a>. PL/pgSQL procedural function converting a distance in degree to meter.</li>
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
          <li>messagingtoolkit-qrcode <a href="http://platform.twit88.com/projects/mt-qrcode">http://platform.twit88.com/projects/mt-qrcode</a>. Enables QRcode creator, the program must be installed with the "NuGet" installer for Visual Studio at <a href="https://www.nuget.org/downloads">https://www.nuget.org/downloads</a>.</li>
          <li>Select.HtmlToPdf.NetCore <a href="https://selectpdf.com/community-edition/">https://selectpdf.com/community-edition/</a>. Enables a .NET web page to be printed or saved as pdf, the program must be installed with the "NuGet" installer for Visual Studio at <a href="https://www.nuget.org/downloads">https://www.nuget.org/downloads</a>.</li>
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