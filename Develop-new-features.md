### Requirements

First of all, you need a working environment composed at least by the next components:

- 1 x Wazuh manager
- 1 x Wazuh API
- 1 x Logstash 
- 1 x Elasticsearch

Once you have all your environment working you'll need also the next tools:

- Node.js 10.21.0
- Yarn 1.22.5
- Git

### Setting up Kibana

```
git clone https://github.com/elastic/kibana -b <TAG> --single-branch --depth=1
cd kibana
yarn kbn bootstrap
```

Now you have Kibana properly configured, let's start it without the Wazuh app:

```
yarn start --no-base-path --server.host="0.0.0.0" --elasticsearch.url="http://elastic" --no-watch
```

Press `ctrl + c` to exit.

### Setting up the Wazuh app

First of all you must increase the inotify limits:

- If you are running Debian, RedHat, or another similar Linux distribution, run the following in a terminal:

```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```

- If you are running ArchLinux, run the following command instead:

```
echo fs.inotify.max_user_watches=524288 | sudo tee /etc/sysctl.d/40-max-user-watches.conf && sudo sysctl --system
```

Now let's configure our app,  you'll need the next tools:

- Node.js 8.14.1

```
cd kibana
mkdir plugins/wazuh
cd plugins/wazuh
git clone https://github.com/wazuh/wazuh-kibana-app -b <BRANCH> --single-branch --depth=1
rm -rf .git*
yarn
```

Start Kibana:

```
yarn start --no-base-path --server.host="0.0.0.0" --elasticsearch.url="http://elastic"
```

If you don't need X-Pack features use this one:

```
yarn start --oss --no-base-path --server.host="0.0.0.0" --elasticsearch.url="http://elastic"
```

The client-side changes should be reflected without any reload from Kibana (press `ctrl + F5` in your browser). The server-side changes will fire a server reload, so it could take a bit more to be reflected.

### Using rsync from your host to the development instance

```
git clone https://github.com/wazuh/wazuh-kibana-app -b <BRANCH>
cd wazuh-kibana-app
// Make some changes
rsync -avh ./ user@kibana_ip:/kibana-path/plugins/wazuh --exclude=.git --exclude=node_modules --delete 
```

If you are using private SSH keys, add this to your rsync command:

```
-e "ssh -i /path/private_key"
```