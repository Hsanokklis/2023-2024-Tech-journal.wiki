## Helpful Info

> The Public IPv4 address will change every new session. `Current IPv4 address in use: 44.210.139.23`
> 
> to access your instance `ssh -i hannelore-elk-key.pem ubuntu@public key`
> 
> Private IPv4 address is : `172.31.87.23`
> 
> When next login your system make sure to start everything again
> * Start in this order: Elasticsearch, Logstash, Kibana
>
> To get to the kibana dashboard type `http://public-ip:5601` into your browser

## Helpful Vocab!


## Lab-Prep 

For now, we will stop filebeat, metricbeat, and logstash on your test system

* sudo systemctl stop filebeat
* sudo systemctl stop metricbeat
* sudo systemctl stop logstash

It also seems we might need some more memory in our AWS instances as we add to our Elastic stack server

* Power off/Stop your server
* From the AWS Console - Change the Instance Type to t2-Large

> _How to change instance_ 
> * Go to Instance state 
> * Choose `stop` 
> * Actions ---> Instance settings ---> Change instance type

* Restart your server/instance and you should be in good shape!

## Step 1: Configuring a Basic Pipeline

_First, let’s test the Logstash installation by running the most basic Logstash pipeline._ 

A Logstash pipeline has two required elements, `input` and `output`, and one optional element, `filter`. The input plugins consume data from a source, the filter plugins modify the data as you specify, and the output plugins write the data to a destination.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/056f1528-e46d-4136-ab92-4833108ac19a)

**To test your Logstash installation, run the most basic Logstash pipeline. For example:**

````
cd /usr/share/logstash
bin/logstash -e 'input { stdin { } } output { stdout {} }'
````

_The -e flag enables you to specify a configuration directly from the command line. Specifying configurations at the command line lets you quickly test configurations without having to edit a file between iterations. The pipeline in the example takes input from the standard input, `stdin`, and moves that input to the standard output, `stdout`, in a structured format._ 

After starting Logstash, wait until you see `Pipeline Started-`The stdin plugin is now waiting for input" or `Successfully started API Endpoint` and then enter `hello world` at the command prompt:

````
hello world

{
"@version" => "1",
"@timestamp" => 2020-12-07T15:00:35.568Z,
"host" => "agelk",
"message" => "hello world"
}
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/29f5426a-67c7-4c71-9b87-ba54e177b850)


Logstash adds timestamp and IP address information to the message. Exit Logstash by issuing a `CTRL-D` command in the shell where Logstash is running.

**Congratulations!** You’ve created and run a basic Logstash pipeline. Next, you learn how to create a more realistic pipeline.

### **`Submit Screenshot of basic pipeline`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e7114070-6020-4b2b-a6db-89c59d6aa4ba)

## Step 2: Basic File Parsing with Logstash

**Download some sample data for testing**

* cd /root or /home/user 
* wget https://download.elastic.co/demos/logstash/gettingstarted/logstash-tutorial.log.gz
* gunzip logstash-tutorial.log.gz

_This is a sample Apache access log we will use for testing_ 

**Next, you create a Logstash configuration pipeline that uses the Beats input plugin to receive events from Beats.**

The following text represents the skeleton of a configuration pipeline:

````
# The # character at the beginning of a line indicates a comment. Use
# comments to describe your configuration.
input {
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
output {
}
````

_This skeleton is non-functional, because the input and output sections don’t have any valid options defined._

**To get started, copy and paste the skeleton configuration pipeline into a file named `first-pipeline.conf` in your home Logstash directory (/usr/share/logstash).**

**Next, configure your Logstash instance to use the Beats input plugin by adding the following lines to the `input section of the `first-pipeline.conf` file:**

````
beats {
        port => "5044"
    }
````

You’ll configure Logstash to write to Elasticsearch later. For now, you can add the following line to the `output` section so that the output is printed to stdout when you run Logstash:

`stdout { codec => rubydebug }`

**When you’re done, the contents of `first-pipeline.conf` should look like this:**

````
input {
    beats {
        port => "5044"
    }
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
output {
    stdout { codec => rubydebug }
}
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9bfac09e-1dd7-450b-b76d-2615862ba6cb)

**To verify your configuration, run the following command:** 
* `bin/logstash -f first-pipeline.conf --config.test_and_exit`

> The `--config.test_and_exit` option parses your configuration file and reports any errors.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/87502027-a968-462b-8e93-ab68993bd083)

### **Configure Filebeat to send Test Log to Logstash**

_We will create a test filebeat YAML file to use for this sample_

**Open a new terminal window (we will want Filebeat and Logstash in separate Windows)**

**Create a new file in /etc/filebeat called `test-filebeat.yml`  with the following lines. Make sure `paths` points to the example Apache log file, `logstash-tutorial.log`, that you downloaded earlier (NOTE - if you copy/paste please make sure that indentations are correct!):**

````
filebeat.inputs:
- type: log
  paths:
    - /path/to/file/logstash-tutorial.log 
Links to an external site.
output.logstash:
  hosts: ["your_server_IP:5044"]
````
### **Start Logstash and Filebeat to send and parse the test log**

**Starting Logstash** 

For the test, from the Logstash terminal, start Logstash with the following command:
* bin/logstash -f first-pipeline.conf --config.reload.automatic

The `--config.reload.automatic` option enables automatic config reloading so that you don’t have to stop and restart Logstash every time you modify the configuration file.

As Logstash starts up, you might see one or more warning messages about Logstash ignoring the `pipelines.yml` file. You can safely ignore this warning. The pipelines.yml file is used for running [multiple pipelinesLinks to an external site.](https://www.elastic.co/guide/en/logstash/7.10/multiple-pipelines.html) in a single Logstash instance. For the examples shown here, you are running a single pipeline.

















































































