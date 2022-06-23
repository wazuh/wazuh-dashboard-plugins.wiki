# How to build a Wazuh App package

## Kibana 7.10 or higher

To build a redistributable package of the Wazuh plugin for Kibana 7.10 or higher, you will need to have installed Kibana dev, please follow this [article](https://github.com/wazuh/wazuh-kibana-app/wiki/Develop-new-features) in case you don't have Kibana dev installed yet.

After you have already mounted Kibana Dev (with bootstrap) and the corresponding NodeJS and Yarn version installed, follow these steps:
1. Move to the Wazuh plugin folder `cd <kibana-path>/kibana/plugins/wazuh`
2. Use the required NodeJS version, install it if necessary: `nvm use`
2. Run the build script `yarn build`
3. Put the Kibana version target, i.e. `7.10.2`

If the above commands were fine, you should have your package under `build/<name>.zip`.

### IMPORTANT:
<p>
Wazuh app 4.1.5 and 4.2.0 are compatible with Kibana 7.11.2, but there is an exception to build this combination of versions.

There is an issue when Wazuh app 4.1.5 or 4.2.0 is built for Kibana 7.11.2 using Kibana dev 7.11.2. There are some incompatibility interfaces, so the Wazuh app stops working after the health check.
The workaround is to build the Wazuh app 4.1.5 or 4.2.0 for Kibana 7.11.2 but using Kibana dev 7.10.2. In this way, the app works properly.
</p> 

----

## Building Wazuh app package for Kibana 7.9 or lower

#### Node.js 8.14.1

If you have Node.js installed but a different version, just use `n` as version manager:

```
# npm install -g n
# n 8.14.1
```

If the command `node -v` shows you a different version, please force using recently installed version:

```
# mv /usr/local/bin/node /usr/bin
# mv /usr/local/bin/npm /usr/bin
# mv /usr/local/bin/npx /usr/bin
```

#### Yarn 1.10.1

We need this Node.js package manager in order to make it work properly:

```
# npm install -g yarn@1.10.1
```

Check your version using `yarn -v`

#### Build your app package

```
$ git clone https://github.com/wazuh/wazuh-kibana-app -b <TAG> --single-branch --depth=1 app
$ cd app
$ yarn
$ yarn build
```

If the above commands were fine, you should have your package under `build/<name>.zip`.

