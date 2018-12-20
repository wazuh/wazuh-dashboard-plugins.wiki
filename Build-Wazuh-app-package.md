## Building Wazuh app package for Kibana 6.5.4

#### Node.js 8.14.0

If you have Node.js installed but a different version, just use `n` as version manager:

```
# npm install -g n
# n 8.14.0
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