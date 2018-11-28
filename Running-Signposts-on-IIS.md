## Install Elastic Search and Kibana 

(https://www.elastic.co/guide/en/elasticsearch/reference/current/windows.html) (Elastic Search Site)

## Compile Ingest and Visualise

In the projects' home folder

type:

```sh
lein uberjar figwheel
```
and

```
lein uberjar visualise
```
Move them to a relevant directory e.g. c:\signposts\visualise and c:\signposts\ingest on the server.

### Running Signposts and Ingester as a service
We use  WinSw (windows service wapper) as a wrapper for the jar files. See the Below link for details.

(https://github.com/kohsuke/winsw/blob/master/doc/installation.md)

download the winsw.exe and copy it to the c:\signposts\visualise and c:\signposts\ingest directories.

The config files in the application directories **winsw.xml** are

```xml
<service>
  <id>signposts-ingester</id>
  <name>Signposts Ingester</name>
  <description>This service runs the Signposts data ingester.</description>
  <workingdirectory>%BASE%\</workingdirectory>
  <executable>jdk1.8.0_121\bin\java.exe</executable>
  <arguments>-jar ingest-0.1.0-SNAPSHOT-standalone.jar</arguments>
  <log mode="roll-by-size">
	<sizeThreshold>10240</sizeThreshold>
	<keepFiles>50</keepFiles>
  </log>
</service>
```

and

```xml
<service>
  <id>signposts-visualise</id>
  <name>Signposts Visualiser</name>
  <description>This service runs the Signposts visualiser app.</description>
  <workingdirectory>%BASE%\</workingdirectory>
  <executable>%JAVA_HOME%\bin\java.exe</executable>
  <arguments>-cp * gov.stockport.sonar.visualise.server</arguments>
  <log mode="roll-by-size">
	<sizeThreshold>10240</sizeThreshold>
	<keepFiles>50</keepFiles>
  </log>
</service>
```
for ingester and visualise respectively

run
```
winsw.exe install <OPTIONS>
```
Use -p username:password to register visualise and ingester as a service

You should now see the applications as a service.


### Running visualise from IIS

Open IIS Manager

Create a new site called Visualise

Point the root to c:\Signposts\visualise\wwwroot directory withe an empty web.config file
