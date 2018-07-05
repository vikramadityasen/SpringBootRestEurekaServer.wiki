Logstash:
Logstash is the data collection pipeline tool. It the first component of ELK Stack which collects data inputs and feeds it to the Elasticsearch. It collects various types of data from different sources, all at once and makes it available immediately for further use.

Elasticsearch:
Elasticsearch is a NoSQL database which is based on Lucene search engine and is built with RESTful APIs. It is a highly flexible and distributed search and analytics engine. Also, it provides simple deployment, maximum reliability, and easy management through horizontal scalability. It provides advanced queries to perform detailed analysis and stores all the data centrally for quick search of the documents. 

Kibana:
Kibana is a data visualization tool. It is used for visualizing the Elasticsearch documents and helps the developers to have an immediate insight into it. Kibana dashboard provides various interactive diagrams, geospatial data, timelines, and graphs to visualize the complex queries done using Elasticsearch. Using Kibana you can create and save custom graphs according to your specific needs.

ELK Stack Installation:

STEP 1: Go to https://www.elastic.co/downloads.
STEP 2: Select and download Elasticsearch.
STEP 3: Select and download Kibana.
STEP 4: Select and download Logstash.
STEP 5: Unzip all the three files to get their folder files.

Installing Elasticsearch:
STEP 6: Now open the elasticsearch folder and go to its bin folder.
STEP 7: Double click on the elasticsearch.bat file to start the elasticsearch server.
STEP 8: To check whether the server has started or not go to the browser and type localhost:9200.

Installing Kibana:
STEP 9: Now open the kibana folder and go to its bin folder.
STEP 10: Double click on the kibana.bat file to start the elasticsearch server.
STEP 11: To check whether the server has started or not go to the browser and type localhost:5601.

Installing Logstash:
STEP 12: Now open the logstash folder.
STEP 13: Create logstash.conf file under C:\logstash-6.3.0\bin as follows: 

                                                input {
                                                  file {
                                                                type => "java"
                                                                path => ["C:\Logs\application.log"]
                                                                start_position => "beginning"
                                                                codec => multiline {
                                                                  pattern => ["^%{YEAR}-%{MONTHNUM}-%{MONTHDAY} %{TIME}.*"]
                                                                  negate => "true"
                                                                  what => "previous"
                                                                }
                                                  }
                                                }

                                                filter {
                                                  #If log line contains tab character followed by 'at' then we will tag that entry as stacktrace
                                                  if [message] =~ "\tat" {
                                                                grok {
                                                                  match => ['message', '^(\tat)']
                                                                  add_tag => ['stacktrace']
                                                  }
                                                }

                                                #Grokking Spring Boot's default log format
                                                  grok {
                                                                match => [ "message", 
                                                                                                   "(?<timestamp>%{YEAR}-%{MONTHNUM}-%{MONTHDAY} %{TIME})\s*%{LOGLEVEL:level} %{NUMBER:pid} --- \[(?<thread>[A-Za-z0-9-]+)\] [A-Za-z0-9.]*\.(?<class>[A-Za-z0-9#_]+)\s*:\s+(?<logmessage>.*)",
                                                                                                   "message",
                                                                                                   "(?<timestamp>%{YEAR}-%{MONTHNUM}-%{MONTHDAY} %{TIME})\s*%{LOGLEVEL:level} %{NUMBER:pid} --- .+?\s*:\s+(?<logmessage>.*)"
                                                                                                ]
                                                                tag_on_failure => "stacktrace"                                                   
                                                  }
                                                  
                                                  #Parsing out timestamps which are in timestamp field thanks to previous grok section
                                                  date {
                                                                match => [ 'timestamp' , 'yyyy-MM-dd HH:mm:ss' ]
                                                  }
                                                }

                                                output {
                                                  # Print each event to stdout, useful for debugging. Should be commented out in production.
                                                  # Enabling 'rubydebug' codec on the stdout output will make logstash
                                                  # pretty-print the entire event as something similar to a JSON representation.
                                                  stdout {codec => rubydebug}

                                                  # Sending properly parsed log events to elasticsearch
                                                  elasticsearch {
                                                   hosts => ["127.0.0.1"]
                                                }
                                                }
                                                
STEP 14: Run the following command:
C:\logstash-6.3.0\bin>logstash -f logstash.conf   
wait to start logstash without any failure/error.

Configure logstash with Kibana:
STEP 15: Open management section of kibana, here we can see logstash.log file is generated under elasticsearch. Index name or pattern: [logstash-]YYYY.MM.DD
STEP 16: Point Kibana to Elasticsearch index(s) of your choice. Logstash creates indices with the name.
STEP 17: Open management section and create index pattern of Kibana. Here we can crete either timebase indices or generic index as mentioned below:
                                a) logstash-* for all the logs 
                                b) logstash-YYYY.MM.DD for timebased logs.
STEP 18: Select @Timestamp to filter the logs.
STEP 19: Now we can find our logs under discover section. we can filer these logs as per our requirement.
