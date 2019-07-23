# Introduction
Kibana has a method to run e2e tests from its plugins, running a special service of Kibana and Elasticsearch. 

This environment uses an Elasticsearch snapshot in the port 9220 and exposes Kibana in the port 5620 of the localhost.
* [Prerequisites](#prerequisites)
  * [Install and configure Filebeat oss](#install-and-configure-filebeat-oss)
  * [Install Google-Chrome](#install-google-chrome)
* [Startup the test server and running the tests](#startup-the-test-server-and-running-the-tests)
* [Write new tests](#write-new-tests)
### Prerequisites

- [Filebeat-oss version](https://www.elastic.co/es/downloads/past-releases#filebeat-oss)
- Google Chrome
- A branch with folder `./test/functional`

In this example, we use a centos 7 server with version 7.2 of Elasticsearch and Kibana for use a Wazuh manager with version 3.9.3. 

[Install Wazuh manager](https://documentation.wazuh.com/3.x/installation-guide/installing-wazuh-server/index.html)
[Install Elastic Stack](https://documentation.wazuh.com/3.x/installation-guide/installing-elastic-stack/index.html)

#### Install and configure Filebeat oss

If Filebeat is installed but you don't know if it's the oss version, do this:

1. Change the settings of filebeat:
```bash
# Need root permission
sudo sed -i -e 's/YOUR_ELASTIC_SERVER_IP:9200/localhost:9220/g' /etc/filebeat/filebeat.yml
```
> Change `YOUR_ELASTIC_SERVER_IP` for the current one in the configuration.

2. Start the kibana server
```bash
cd [path/to]/kibana
yarn test:ui:server
```

3. Execute a Filebeat test output:
```bash
sudo filebeat test output
```
You have 3 possible outputs:

1. Your Filebeat is oss version
```bash
elasticsearch: http://localhost:9220...
  parse url... OK
  connection...
    parse host... OK
    dns lookup... OK
    addresses: ::1, 127.0.0.1
    dial up... OK
  TLS... WARN secure connection disabled
  talk to server... OK
  version: 7.2.0-SNAPSHOT
```
If you got this output, skip to the next step.

2. The Elasticsearch server is not running
```bash
elasticsearch: http://localhost:9220...
  parse url... OK
  connection...
    parse host... OK
    dns lookup... OK
    addresses: ::1, 127.0.0.1
    dial up... ERROR dial tcp [::1]:9220: connect: connection refused
```
Something in your Filebeat configuration or Elastic Stack is bad, check your install or try to execute again the before commands

3. Your Filebeat is not oss version
```bash
elasticsearch: http://localhost:9220...
  parse url... OK
  connection...
    parse host... OK
    dns lookup... OK
    addresses: ::1, 127.0.0.1
    dial up... OK
  TLS... WARN secure connection disabled
  talk to server... ERROR Connection marked as failed because the onConnect callback failed: This Beat requires the default distribution of Elasticsearch. Please upgrade to the default distribution of Elasticsearch from elastic.co, or downgrade to the oss-only distribution of beats
```

If you got this output remove filebeat of your system:
```bash
sudo yum remove filebeat
```

We install Filebeat on our system with these commands, if you use another version of Elastic or your environment is different, modify the commands.

```bash
# Download Filebeat oss
wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-oss-7.2.0-x86_64.rpm
# or using curl
curl -so filebeat-oss-7.2.0-x86_64.rpm https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-oss-7.2.0-x86_64.rpm

# Install with RPM
rpm -i filebeat-oss-7.2.0-x86_64.rpm

# Add the config files
curl -so /etc/filebeat/filebeat.yml "https://raw.githubusercontent.com/wazuh/wazuh/$wazuh_version/extensions/filebeat/7.x/filebeat.yml"
curl -so /etc/filebeat/wazuh-template.json "https://raw.githubusercontent.com/wazuh/wazuh/$wazuh_version/extensions/elasticsearch/7.x/wazuh-template.json"

# Change the ip/port of elastic
sudo sed -i -e 's/YOUR_ELASTIC_SERVER_IP:9200/localhost:9220/g' /etc/filebeat/filebeat.yml

# then restart the Wazuh manager:
sudo systemctl restart wazuh-manager
```
Now you have the Oss version of Filebeat installed.

#### Install Google-Chrome
For install Google-Chrome in centos we use this commands:

```bash
# Add the repository
cat > /etc/yum.repos.d/google-chrome.repo << EOF
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl.google.com/linux/linux_signing_key.pub
EOF

# Install with yum
sudo yum install google-chrome-stable
```

---

### Startup the test server and running the tests

For run the tests are necessary to use two commands, the first start the server of Kibana and Elasticsearch and 
the second create a webdriver instance to execute the instruction inside the tests. 

Both commands are executed in the Wazuh application path, start the server first.

```bash
cd [/path/to/]kibana/plugins/wazuh

yarn test:ui:server
```

After a few minutes, you got this output.

![Screenshot from 2019-07-15 12-16-59](https://user-images.githubusercontent.com/3064506/61209647-9e564700-a6fa-11e9-91a8-768eb379c97c.png)

At this moment you can run the tests

```bash
yarn test:ui:runner
```
![Screenshot from 2019-06-28 17-06-58](https://user-images.githubusercontent.com/3064506/60352133-8034db00-99c7-11e9-9dc2-bdc408f9f3c1.png)

---
### Write new tests
To write the tests we rely on the official documentation of Kibana:

* https://www.elastic.co/guide/en/kibana/7.2/development-functional-tests.html
* https://www.elastic.co/guide/en/kibana/7.2/development-plugin-functional-tests.html

The folder `./test/functional` has this structure:

```bash
functional/
├── apps
├── es_archives
├── page_objects
├── services
└── config.js
``` 
To explained how to write tests we use an example, this example is `the welcome manager view should have 'Ruleset' link`.

The first step is to locate if the environment has any test for the `Management' view, in this case, it has no test. As we will add many tests in the future to verify other behaviors in the 'Management' view, we create this structure:

```bash
functional/
└──apps
   └── management
       ├── _welcome.js
       └── index.js
```

The index file is used as an entry point to define the status of the environment before and after to execute the tests.

```js
export default function ({ getService, loadTestFile }) {
  const browser = getService('browser');

  describe('Overview ', () => {

    before(async () => {
      await browser.setWindowSize(1200, 800);
    });
    
    loadTestFile(require.resolve('./_welcome')); // Load the _welcome tests
  });
}
```

In the `before` function, we set the browser size to 1200x800px and then load them from the `_welcome.js` file.

The tests in the `_welcome.js` file may have a function` before` more to define some special state in the environment. This is possible by the test structure:

* `describe ('message', () => {* code *}`: the `describe` function contains the test set of a use case. Within this function, you can insert the functions `before`, `after` and ` it`

* `before (() => {* code *})`: contains the instruction to configure the environment required to run the tests. All the code within this function is executed before the tests.

* `after (() => {* code *})`: same as the `before` function but the code is executed after the tests.

* `it ('message', () => {* code *})`: each `it` function is a test, it can contain one or more `expect` functions. The `expect` function is the responsible for comparing the result of the code execution with the expected result.

This is the code of the `_welcome.js` file:

```js
import expect from '@kbn/expect';

export default function({ getService, getPageObjects }) {
  const PageObjects = getPageObjects([ 'common' ]);
  const testSubjects = getService('testSubjects');
  const find = getService('find');

  describe('welcome', () => {
    before(async function () {
      await PageObjects.common.navigateToApp('wazuh');
      await PageObjects.common.waitUntilUrlIncludes('tab=welcome');
      await testSubjects.click('wzMenuManagement');
    });

    it('should have `Ruleset` link', async () => {
      const RulesetSelector = '#kibana-body > div > div > div > div.application.ng-scope.tab-manager > div > div.ng-scope.layout-align-start-stretch.layout-column > div > react-component > div > div > div:nth-child(1) > div > div:nth-child(3) > div:nth-child(1) > button'
      const RulesetButton = await find.byCssSelector(RulesetSelector);
      expect(await RulesetButton.getVisibleText()).to.contain('Ruleset');
    });

  });
}
```

Finally, add the tests to the `testFiles` property of the` config.js` file in the root of the `functional` folder.
```js
// Some code...

  return {
    testFiles: [
      require.resolve('./apps/wazuh'),
      require.resolve('./apps/api'),
      require.resolve('./apps/health_check'),
      require.resolve('./apps/overview'),
      require.resolve('./apps/management'), // The new tests
    ],

// The rest of the code...
```

At this moment the tests are ready to execute.

```bash
cd [/path/to/]kibana/plugins/wazuh

yarn test:ui:server

# When the server is ready
yarn test:ui:runner
```

