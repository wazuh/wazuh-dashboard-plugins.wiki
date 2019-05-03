#### How to fix already created indices

Stop Logstash:

```
systemctl stop logstash
```

Ensure the template is inserted:

```
curl https://raw.githubusercontent.com/wazuh/wazuh/3.9/extensions/elasticsearch/wazuh-elastic6-template-alerts.json | curl -XPUT 'http://elastic_ip:9200/_template/wazuh' -H 'Content-Type: application/json' -d @-
```

Check if the template was inserted:

```
curl elastic:9200/_cat/templates/wazuh
```

You should see:

```
wazuh [wazuh-alerts-3.x-*] 0 
```

#### Reindex

Assuming the only one affected index is `wazuh-alerts-3.x-2019.01.29` (repeat this procedure if you have more affected indices):

1) Reindex affected index into a backup index:

```
curl -X POST "elastic_ip:9200/_reindex" -H 'Content-Type: application/json' -d'
{
	"source": {
		"index": "wazuh-alerts-3.x-2019.01.29"
	},
	"dest": {
		"index": "wazuh-alerts-3.x-backup"
	}
}
'
```

2) Remove affected index:

```
curl -XDELETE elastic_ip:9200/wazuh-alerts-3.x-2019.01.29
```


3) Reindex backup index into a new index (using same name as before):

```
curl -X POST "elastic_ip:9200/_reindex" -H 'Content-Type: application/json' -d'
{
	"source": {
		"index": "wazuh-alerts-3.x-backup"
	},
	"dest": {
		"index": "wazuh-alerts-3.x-2019.01.29"
	}
}
'
```

4) Remove backup index:

```
curl -XDELETE elastic_ip:9200/wazuh-alerts-3.x-backup
```

#### Resume Logstash once finished

```
systemctl restart logstash
```

