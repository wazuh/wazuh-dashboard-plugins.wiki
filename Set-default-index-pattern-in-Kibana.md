Next snippet will set `wazuh-alerts-3.x-*` as the default index pattern for Kibana.

```sh
default_index="/tmp/default_index.json"
cat > ${default_index} << EOF
{
  "changes": {
    "defaultIndex": "wazuh-alerts-3.x-*"
  }
}
EOF

curl -POST "http://localhost:5601/api/kibana/settings" -H "Content-Type: application/json" -H "kbn-xsrf: true" -d@${default_index}
rm -f ${default_index}
```

Feel free to change it on your own.

