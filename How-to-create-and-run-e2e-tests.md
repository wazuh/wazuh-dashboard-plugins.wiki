# Introduction
Kibana has a method to run e2e tests from its plugins, running a special service of Kibana and Elasticsearch. 

### Prerequisites

- [Filebeat-oss version](https://www.elastic.co/es/downloads/past-releases#filebeat-oss)
- Google Chrome
- Branch with folder `./test/functional`

### Startup the test server and running the tests

Before startup, the server you need to change the Filebeat configuration to select the correct Elasticsearch service.

In the terminal execute this command to modify your `filebeat.yml` config file.

```bash
# Need root permission
sed -i -e 's/YOUR_ELASTIC_SERVER_IP:9200/localhost:9220/g' /etc/filebeat/filebeat.yml
```

> Change `YOUR_ELASTIC_SERVER_IP` to the current one in the configuration.

Now go to the plugin path and execute this command:

```bash
cd [/path/to/]kibana/plugins/wazuh

yarn test:ui:server
```

After a few minutes, you got this output.

![Screenshot from 2019-07-15 12-16-59](https://user-images.githubusercontent.com/3064506/61209647-9e564700-a6fa-11e9-91a8-768eb379c97c.png)

Finish to running the tests execute this command:

```bash
yarn test:ui:runner
```
![Screenshot from 2019-06-28 17-06-58](https://user-images.githubusercontent.com/3064506/60352133-8034db00-99c7-11e9-9dc2-bdc408f9f3c1.png)

### Write new tests
To write the tests I base myself on the official documentation of Kibana:
* https://www.elastic.co/guide/en/kibana/7.2/development-functional-tests.html
* https://www.elastic.co/guide/en/kibana/7.2/development-plugin-functional-tests.html
