### Logstash 

```
cd /home/vagrant
wget https://snapshots.elastic.co/downloads/logstash/logstash-<VERSION>-SNAPSHOT.tar.gz
tar -xvf logstash-<VERSION>-SNAPSHOT.tar.gz
rm -f logstash-<VERSION>-SNAPSHOT.tar.gz
mv logstash-<VERSION>-SNAPSHOT.tar.gz logstash
mkdir ./config/conf.d
```

Copy `01-wazuh.conf` to `/home/vagrant/logstash/config/conf.d/01-wazuh.conf`

Edit /home/vagrant/logstash/config/pipelines.yml as follow:

```
- pipeline.id: main
  path.config: "/home/vagrant/logstash/config/conf.d/*.conf"
```

Run:

```
./bin/logstash --path.settings /home/vagrant/logstash/config
```

### Filebeat 

```
cd /home/vagrant
wget https://snapshots.elastic.co/downloads/beats/filebeat/filebeat-<VERSION>-SNAPSHOT-linux-x86_64.tar.gz
tar -xvf filebeat-<VERSION>-SNAPSHOT-linux-x86_64.tar.gz
rm -f filebeat-<VERSION>-SNAPSHOT-linux-x86_64.tar.gz
mv filebeat-<VERSION>-SNAPSHOT-linux-x86_64 filebeat
```

Edit configuration `/home/vagrant/filebeat/filebeat.yml` to fit our requirements.

Run:

```
./filebeat -c /home/vagrant/filebeat/filebeat.yml
```

Note: Change permissions for `/var/ossec/logs/alerts/alerts.json` for the user `vagrant` (the user you are using).

### Kibana

Node.js, Yarn required.

```
git clone https://github.com/elastic/kibana -b <BRANCH> --single-branch --depth=1
cd kibana
yarn kbn bootstrap
yarn start --oss --no-base-path --server.host="0.0.0.0" 
```

### Elasticsearch

After setting up Kibana, just move to the Kibana directory and launch the proper script.

```
cd kibana
yarn es snapshot -E path.data=../data/
```
