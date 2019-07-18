# Introduction
Kibana has a method to run e2e tests from its plugins, running a special service of Kibana and Elasticsearch. 

### Prerequisites

- [Filebeat-oss version](https://www.elastic.co/es/downloads/past-releases#filebeat-oss)
- Google Chrome
- A branch with folder `./test/functional`

### Startup the test server and running the tests

Before startup the server, you need to change the Filebeat configuration to select the correct Elasticsearch service.

In the terminal execute this command to modify your `filebeat.yml` config file.

```bash
# Need root permission
sed -i -e 's/YOUR_ELASTIC_SERVER_IP:9200/localhost:9220/g' /etc/filebeat/filebeat.yml
```

> Change `YOUR_ELASTIC_SERVER_IP` for the current one in the configuration.

Now go to the plugin path and execute this command:

```bash
cd [/path/to/]kibana/plugins/wazuh

yarn test:ui:server
```

After a few minutes, you got this output.

![Screenshot from 2019-07-15 12-16-59](https://user-images.githubusercontent.com/3064506/61209647-9e564700-a6fa-11e9-91a8-768eb379c97c.png)

Finish to running the tests execute this command:

```bash
yarn test:ui:runner
```
![Screenshot from 2019-06-28 17-06-58](https://user-images.githubusercontent.com/3064506/60352133-8034db00-99c7-11e9-9dc2-bdc408f9f3c1.png)

### Write new tests
To write the tests I base myself on the official documentation of Kibana:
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

The first step is to locate if the environment has any tests for the `Administration` view, in this case, don't have any tests. Because we add a lot of tests in the future to check some behavior in the `Management` view, we make this structure:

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

  describe('Overview ', function () {
    this.tags(['smoke']);

    before(async function () {
      await browser.setWindowSize(1200, 800);
    });
    
    loadTestFile(require.resolve('./_welcome')); // Load the _welcome tests
  });
}
```

In the before function, we set the size of the browser to 1200x800px and afterload the tests in `_welcome.js` file.

The tests in the `_welcome.js` file can have one or more before functions to define the environment. This is possible for the structure of the test:

* `describe('message', () => {*code*}`: The describe function contains the test suite of a use case. Inside this function, you can insert `before`, `after` and `it` functions.

* `before(() => {*code*})`: Contain the instruction to set the required environment to run the tests. All code inside this function is executed before the tests.

* `after(() => {*code*})`: Same the before function but the code is executed after the tests.

* `it('message', () => {*code*})`: every function `it` is a test, this can contain one or many `expect` function. The `expect` function is responsible to compare the result of the code execution with the expected result of the tests.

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

To finish add the tests to the property `testFiles` of `config.js` file in the root of the functional folder.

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

### Services
Services explained here...

### Page Objects
Page object explained here...

### Fixtures
Fixtures explained here...

### Es_archives
Es_archives explained here...


