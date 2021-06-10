## Building Wazuh app package for Kibana 7.10 or higher

To build the Wazuh plugin to the new Kiban platform you will need to have installed Kibana dev, please follow this [article](https://github.com/wazuh/wazuh-kibana-app/wiki/Develop-new-features) in case you don't.

After you have already mounted Kibana dev (with bootstrap) and the corresponding NodeJs and Yarn version installed follow these steps:
1. Move to the Wazuh plguin folder `cd <kibana-path>/kibana/plugins/wazuh`
2. Run the build script `yarn build`
3. Put the Kibana version target i.e. `7.10.2`

If the above commands were fine, you should have your package under `build/<name>.zip`.

----

## Building Wazuh app package for Kibana 7.9 or lower

#### Node.js 8.14.1

If you have Node.js installed but a different version, just use `n` as version manager:

```
# npm install -g n
# n 8.14.1
```

If the command `node -v` shows you a different version please force to use recently installed version:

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

