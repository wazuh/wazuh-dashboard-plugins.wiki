# Introduction
Kibana has a method to run e2e tests from its plugins, running a special service of Kibana and Elasticsearch. 

This environment uses an Elasticsearch snapshot in the port 9220 and exposes Kibana in the port 5620 of the localhost.
* [Prerequisites](#prerequisites)
  * [Install Chrome](#install-chrome)
* [Running the tests](#running-the-tests)
* [Write new tests](#write-new-tests)
### Prerequisites

- Chromium
- A branch with folder `./test/functional`

In this example, we use a centos 7 server with version 7.2 of Elasticsearch and Kibana for use a Wazuh manager with version 3.9.3. 

[Install Wazuh manager](https://documentation.wazuh.com/3.x/installation-guide/installing-wazuh-server/index.html)
[Install Elastic Stack](https://documentation.wazuh.com/3.x/installation-guide/installing-elastic-stack/index.html)

#### Install Chrome
For install Google-Chrome in centos we use these commands:

```bash
cat > /etc/yum.repos.d/google-chrome.repo << EOF
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl.google.com/linux/linux_signing_key.pub
EOF

yum install -y google-chrome-stable
```

---

### Running the tests

To run the tests, an instance of Kibana and Elasticsearch is required. We recommend using a non-production server because the tests make changes to the configuration of Kibana.

The first step is to configure the environment to specify the addresses and credentials of Kibana and Elasticsearch:

```bash
# Specify the address and credentials of Kibana
export TEST_KIBANA_URL=https://kibana:password@my-kibana-instance.internal.net:443

# Specify the address and credentials of Elasticsearch
export TEST_ES_URL=https://elastic:password@my-es-cluster.internal.net:9200
```

The last step is to navigate to the Wazuh application and run the tests.
```bash
# Navigate to Wazuh-app path
cd /[path]/[to]/kibana/plugins/wazuh

# Run the tests
yarn test:ui:runner
```
![Screenshot from 2019-06-28 17-06-58](https://user-images.githubusercontent.com/3064506/60352133-8034db00-99c7-11e9-9dc2-bdc408f9f3c1.png)


More info in the Kibana documentation: [Delevelopment functional tests](https://www.elastic.co/guide/en/kibana/current/development-functional-tests.html)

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

