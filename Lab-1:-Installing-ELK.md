First, you need to add Elastic’s signing key so that the downloaded package can be verified (skip this step if you’ve already installed packages from Elastic):

``` wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add - ```
 

For Debian based OS's like Ubuntu, we need to then install the apt-transport-https package:

```
sudo apt-get update
sudo apt-get install apt-transport-https
```

The next step is to add the repository definition to your system:

```echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list```
 

To install a version of Elasticsearch that contains only features licensed under Apache 2.0 (aka OSS Elasticsearch):

```echo "deb https://artifacts.elastic.co/packages/oss-7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list```
 

All that’s left to do is to update your repositories and install Elasticsearch:

```
sudo apt-get update
sudo apt-get install elasticsearch
 ```

Elasticsearch configurations are done using a configuration file that allows you to configure general settings (e.g. node name), as well as network settings (e.g. host and port), where data is stored, memory, log files, and more.

For our example, since we are installing Elasticsearch on a local VM, it is a good best practice to bind Elasticsearch to either a private IP or localhost:

```sudo vim /etc/elasticsearch/elasticsearch.yml```

the following should be updated/uncommented/added to the Network section.  For <PrivateIP> use the IP of your VM
```
network.host: "<PrivateIP>"
http.port:9200
cluster.initial_master_nodes: ["<PrivateIP>"]
 ```

To run Elasticsearch, use:

sudo service elasticsearch start
 

To confirm that everything is working as expected, point curl (if using server with no GUI) or your browser to http://localhost:9200, and you should see something like the following output:
```
{
  "name" : "ip-172-31-10-207",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "bzFHfhcoTAKCH-Niq6_GEA",
  "version" : {
    "number" : "7.1.1",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "7a013de",
    "build_date" : "2019-05-23T14:04:00.380842Z",
    "build_snapshot" : false,
    "lucene_version" : "8.0.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
 ```

Installing Logstash
Logstash requires Java 8 or Java 11 to run so we will start the process of setting up Logstash with:
```
sudo apt-get install default-jre
```
Verify java is installed:
```
java -version
```
```
openjdk version "1.8.0_191"
OpenJDK Runtime Environment (build 1.8.0_191-8u191-b12-2ubuntu0.16.04.1-b12)
OpenJDK 64-Bit Server VM (build 25.191-b12, mixed mode)
Since we already defined the repository in the system, all we have to do to install Logstash is run:
```
sudo apt-get install logstash
```
Before you run Logstash, you will need to configure a data pipeline. We will get back to that once we’ve installed and started Kibana.

Installing Kibana
As before, we will use a simple apt command to install Kibana:
```
sudo apt-get install kibana
```
Open up the Kibana configuration file at: /etc/kibana/kibana.yml, and make sure you have the following configurations defined - replace <YourPrivateIP> with the IP of your Ubuntu system.
```
server.port: 5601
server.host: '<YourPrivateIP>'
elasticsearch.hosts: ["http://<YourPrivateIP>:9200"]
 ```
```
These specific configurations tell Kibana which Elasticsearch to connect to and which port to use.

Now, start Kibana with:
```
sudo service kibana start
```
NOTE: It might take a few minutes for Kibana to actually start - even though it says the service is running

Open up Kibana in your browser with: http://<YourPrivateIP>:5601. You will be presented with the Kibana home page.


Installing Beats
The various shippers belonging to the Beats family can be installed in exactly the same way as we installed the other components.

As an example, let’s install Metricbeat:
```
sudo apt-get install metricbeat
```
You also need to edit /etc/metricbeat/metricbeat.yml and go to the "Outputs" section.  Change output.elasticsearch host to use your IP instead

To start Metricbeat, enter:
```
sudo service metricbeat start
```
Metricbeat will begin monitoring your server and create an Elasticsearch index which you can define in Kibana. In the next step, however, we will describe how to set up a data pipeline using Logstash.

 

Shipping some data
For the purpose of this lab, there are some sample data containing Apache access logs that is refreshed daily. You can download the data from https://s3.amazonaws.com/logzio-elk/apache-daily-access.log (Links to an external site.).  You can download this to your Ubuntu system via a browser or using wget

Next, create a new Logstash configuration file at: /etc/logstash/conf.d/apache-01.conf:
```
sudo vim /etc/logstash/conf.d/apache-01.conf
```
Enter the following Logstash configuration (change the path to the file you downloaded accordingly):
```
input {

file {

path => "/home/ubuntu/apache-daily-access.log"

start_position => "beginning"

sincedb_path => "/dev/null"

}

}

filter {

grok {

match => { "message" => "%{COMBINEDAPACHELOG}" }

}

date {

match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]

}

geoip {

source => "clientip"

}

}

output {

elasticsearch {

hosts => ["localhost:9200"]

}

}
```
Start Logstash with:
```
sudo service logstash start
```
If all goes well, a new Logstash index will be created in Elasticsearch, the pattern of which can now be defined in Kibana.

In Kibana, go to Stack Management → Kibana -> Index Patterns. Kibana should display the Logstash index and along with the Me