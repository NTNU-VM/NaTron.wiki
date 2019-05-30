This document gives a quick how-to introduction to access and read data from the NaTron database from R and focus is on using the [dplyr](https://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html) and [tidyr](ftp://cran.r-project.org/pub/R/web/packages/tidyr/vignettes/tidy-data.html) packages for database connection, data retrieval and structuring. Alternatives for connecting to a postgresSQL database are [RPostgreSQL](https://cran.r-project.org/web/packages/RPostgreSQL/index.html) or the [Rpostgres](https://github.com/rstats-db/RPostgres). 

For interacting with spatial layers of the database (PostGIS layers) use [postGIStools](https://cran.r-project.org/web/packages/postGIStools/vignettes/postGIStools-vignette.html) or [rpostgisLT](https://cran.r-project.org/web/packages/rpostgisLT/index.html).

The text assumes basic working knowledge in R and a faint grasp of relational databases and SQL. Reading the general [vignett to dplyr](https://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html) and dplyr's [database vignett](https://cran.r-project.org/web/packages/dplyr/vignettes/databases.html) also helps if you'r not familiar with this package before. 

Usage assumes that you are briefly familiar with the structure and content of the NaTron database. There is a online visualization of the database available [here](https://natron.vm.ntnu.no/DataCollection/dbDocumentation/rdbms/). 

### Create db connection.

First you need to create a connection to the database. Here, this is done by the src\_postgres command from dplyr. The command takes as input the server address at which the database is located (host), database name (dbname), username and password. Please also note that you should **never store passwords inside scripts**. Below, we use a an integrated popup function in R studio so that we don't have to write the psw into the script in plaintext. 

``` r
# creating db connection object
library(dplyr)
library(dbplyr) 
natron_db <- src_postgres(host="vm-srv-zootron.vm.ntnu.no", # NB server adress may change soon to natron
                        dbname="natron", 
                        user=rstudioapi::askForPassword("Please enter your user"),
                        password=rstudioapi::askForPassword("Please enter your psw"),
                        options="-c search_path=public"
                        )
```

Replace "server\_adress", "username" and "password" with appropriate.

Don't forget to disconnect from the database after you are finished with your section (typical this is put at the bottom of the section of your script dealing with data import).

``` r
## disconnect
dbDisconnect(natron_db$con)
```

**One note before starting:** If you are unlucky enough to be working on a windows machine, you may or may not need to adjust the encoding.
``` r
# Run if on windows-machine, redundant from Linux (for mac we don't know)
postgresqlpqExec(nofa_db$con, "SET client_encoding = 'windows-1252'")
```
### Accessing data
Data accessing is rather straightforward using the dplyr package and the "tbl" command. Please read the [dplyr vignett](https://cran.r-project.org/web/packages/dplyr/vignettes/dplyr.html) for explanation of syntax if you are unfamiliar with this package. Two main points. Firstly you run queries towards the database as you would with any local object loaded in memory. i.e. there is no need for learning any SQL. Secondly, dplyr will not fetch any data before explicitly asked. Hence, you are able to do selects and joins inside the database and only fetch the resulting output for final plotting or analyses for download to your local computer.  

``` r
# Example: Get the event data and filter out a specific dataset.  
events <- tbl(natron_db,"event_view") %>% filter(datasetName == "10-års vernedevassdrag")

# Fetch the data (the above command will only create an SQL query
# ready to be sendt to the database). 
events_local <- collect(events)
``` 


### Database structure

NaTron is structured along with Darwin Core (DwC) classes, and for the main parts largely follows [DwC terms](http://rs.tdwg.org/dwc/terms/). Main tables contain only the globally unique ID of the term (e.g. samplingProtocolID or taxonID) which is a UUID. The textual human-readable form is found in lookup tables. You probably instead want to access the data from the pre-compiled [views](http://www.postgresqltutorial.com/postgresql-views/). The main public views are
- **event_view:** Information on the sampling events.
- **location_view:** Information on locations.
- **occurrence_view:** Information on the occurrences of organisms.
- **mof_extention_view:** Holds measurement and facts from events and occurrences. This is stored in a [long format table](https://www.theanalysisfactor.com/wide-and-long-data/). See e.g. [this post](http://www.cookbook-r.com/Manipulating_data/Converting_data_between_wide_and_long_format/) for a quick guide to converting between long and wide format in R. 

Views with non-pubic data (e.g. data within embargo or that have not yet undergone quality control before publishing) are identified with adding the suffix "_intra_vm" (e.g. "event_view_intra_vm"). These are stored inn the data shcema of the database (replace the last line of the connection script with "options="-c search_path=data"). 



### Accessing data
Data accessing is rather straightforward using the dplyr package and the "tbl" command. Please read the [dplyr vignett](https://cran.r-project.org/web/packages/dplyr/vignettes/dplyr.html) for explanation of syntax if you are unfamiliar with this package. Two main points. Firstly you run queries towards the database as you would with any local object loaded in memory. i.e. there is no need for learning any SQL. Secondly, dplyr will not fetch any data before explicitly asked. Hence, you are able to do selects and joins inside the database and only fetch the resulting output for final plotting or analyses for download to your local computer.  
``` r
# Example: Get the event data and filter out a specific dataset.  
events <- tbl(natron_db,"event_view") %>% filter(datasetName == "10-års vernedevassdrag")

# Fetch the data (the above command will only create an SQL query
# ready to be sendt to the database). 
events_local <- collect(events)
``` 
Note that you can also use SQL directly. However, note that you would need to treat table and variable names with capital letters (camelcase style) in a special way. PostgreSQL want's those in quotes (""), but with a twist when sent from R.
``` r
events <- tbl(natron_db,sql("select * from event_view where \"datasetName\" = '10-års vernedevassdrag'")
events_local <- collect(events)
```
## Examples 

### List datasets with datasetID
``` r
datasets_in_natron <- tbl(natron_db,"event_view_intra_vm") %>%
  dplyr::select(datasetName,datasetID) %>%
  distinct() %>%
  collect()
```

### Download all data for a specific dataset and join event and occurrences
``` r
## Download event and occurrence table
events_urbanecol <- tbl(natron_db,"event_view_intra_vm") %>% 
  filter(datasetID=="2dd201ea-0f78-4223-aacc-7fe78e175ad1") %>%
  collect()

occurrence_urbanecol <- tbl(natron_db,"occurrence_view_intra_vm") %>% 
  filter(datasetID=="2dd201ea-0f78-4223-aacc-7fe78e175ad1") %>%
  collect()

## join occurrence and event table
data_urban_ecol <- left_join(occurrence_urbanecol,events_urbanecol) 
```
### Spatial data [in progress]
Using postGIStools to download spatial parts of the database directly as a spatial data frame type from the sp package. Note that this package needs the RPostgreSQL package to set up a connection. 

``` r
library(RPostgreSQL)
library(postGIStools)

# first set up a new connection using RPostgreSQL
drv<-dbDriver("PostgreSQL")
con<- dbConnect(drv,dbname="natron",
				host="vm-srv-zootron.vm.ntnu.no",
	            user=rstudioapi::askForPassword("Please enter your user"),
	            password=rstudioapi::askForPassword("Please enter your psw")
)

# Fetch data - need example of view with geom column - in progress....
#sql_q <-"SELECT * FROM event_view where \"datasetName\" = '10-års vernedevassdrag'"
#rs <- get_postgis_query (con,sql_q,geom_name = "geom")
#class(rs)
```

