#Running Development Environment

## Setting up elastic search
From the Sonar console run go.sh or go.cmd this will get the docker images for elastic search and Kibana build them and run them. One problem is that the elastic search image will not run so type `docker ps` to see if the Elastic Search container is running. If not type `docker run infra_elasticsearch` this will start the container. Gor to the ingest folder and type `ingest` this will import dummy data into elastic search. 

## Running the application

In the visualise folder type

`lein figwheel`

This will compile and run the application. If there are compilation errors in both the clojure and clojurescipt these will show up here.

Type

`localhost:3449 `

![Visualise Login Screen](https://github.com/smbc-digital/signposts/blob/master/docs/signposts-login.png?raw=true)

in you web browser and the application should appear. 

In the login screen type 'elastic' as your username and type 'changeme' as the password

You will see the welcome screen below

### Welcome Page 
![Visualise Welcome Screen](https://github.com/smbc-digital/signposts/blob/master/docs/visualise.png?raw=true)

### Search results (fake data0
![Visualise Search Results](https://github.com/smbc-digital/signposts/blob/master/docs/Search-results.png?raw=true)


# Common problems

Sometimes elastic search stops. You will be unauthenticad. Go to the shell and type  `docker run infra_elasticsearch`