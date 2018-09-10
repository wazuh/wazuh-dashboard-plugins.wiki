## Building Wazuh app package for Kibana 6.4.0

#### Node.js 8.11.4

If you have Node.js installed but a different version, just use `n` as version manager:

```
# npm install -g n
# n 8.11.4
```

If the command `node -v` shows you a different version please force to use recently installed version:

```
# mv /usr/local/bin/node /usr/bin
# mv /usr/local/bin/npm /usr/bin
# mv /usr/local/bin/npx /usr/bin
```

#### Yarn 1.6.0

We need this Node.js package manager in order to make it work properly:

```
# npm install -g yarn@1.6.0
```

Check your version using `yarn -v`

#### Unset NODE_ENV variable

```
$ unset NODE_ENV
```

#### Build your app package

```
$ git clone https://github.com/wazuh/wazuh-kibana-app -b <TAG> --single-branch --depth=1 app
$ cd app
$ yarn
$ yarn build
```

If the above commands were fine, you should have your package under `build/<name>.zip`.

#### Final notes

- You don't need to take care about `.git*` files/folders
- You don't need to use NODE_ENV as production
- You don't need to create kibana/wazuh folders, building command creates it by itself before package the zip file.