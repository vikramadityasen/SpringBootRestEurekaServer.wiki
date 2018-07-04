Steps to integrate zookeeper in your services

**Step 1:**
Download zookeeper from the below link
https://archive.apache.org/dist/zookeeper/stable/

**Step 2:**
Extract the downloaded zookeeper-x.x.xx.zip or zookeeper-x.x.xx.tar.gz using your favroute extractor tool anywhere on your file system.
                
**Step 3:**
Create zoo.cfg file under 'zookeeper-x.x.xx/conf/' and paste below 3 line configuration in it and save.
                
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181
                
**Step 4:**
Run server on your local machine
execute below command under folder /bin which is inside your zookeeper unziped folder
zkServer.cmd
zkCli.cmd

**Step 5:**
Now you can create zNodes by using below commands
For Create,
create /config/application,{profile_name}/property.name value
For Get
get /config/application,{profile_name}/property.name
For Set
set /config/application,{profile_name}/property.name new_value
                
here 'config' is base path for creating configuration & for common configuration you can add under 'config/application,{profile}/'
and your service related configuration goes under your service name configuration i.e. '/config/service_name,{active_profile}/'

**Step 6:**
Required dependency

`<dependency>`
  `<groupId>org.springframework.cloud</groupId>`
  `<artifactId>spring-cloud-starter-zookeeper-config</artifactId>`
`</dependency>`
`<dependency>`
  `<groupId>org.springframework.boot</groupId>`
  `<artifactId>spring-boot-configuration-processor</artifactId>`
  `<optional>true</optional>`
`</dependency>`


And add below properties in bootstrap.properties file under resources folder

# The name of the application (microservice)
spring.application.name: your_service_name
# The connection string to for your Zookeeper instance.
spring.cloud.zookeeper.connectString: localhost:2181
# Enable auto refresh ou properties values when the config is changed in Zookeeper
spring.cloud.zookeeper.config.watcher.enabled=true

**You can also refer below link for detailed steps.**
[zookeeper configuration](https://www.stackextend.com/zookeeper/centralized-configuration-with-apache-zookeeper/)
