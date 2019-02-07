### Branches

- The [stable](https://github.com/wazuh/wazuh-kibana-app/tree/stable) branch has the latest **stable** changes. It also has the same code as the latest released package.
- The [master](https://github.com/wazuh/wazuh-kibana-app/tree/master) branch has the latest -**not yet released**- changes. It's not necessarily broken but you have no warranty about it.
- Numbered branches such [3.7-6.5](https://github.com/wazuh/wazuh-kibana-app/tree/3.7-6.5), [3.7-6.4](https://github.com/wazuh/wazuh-kibana-app/tree/3.7-6.4)... are usually stable branches but you have no warranty about them.

### Tags

- All our tags such as [v3.7.0-6.5.1](https://github.com/wazuh/wazuh-kibana-app/tree/v3.7.1-6.5.1) are **stable** if they are used with the right versions (Wazuh, Elastic). Each tag provides the code for all our packages, this means that our tag [v3.7.0-6.5.1](https://github.com/wazuh/wazuh-kibana-app/tree/v3.7.1-6.5.1) has the same code as our package for Wazuh 3.7.0 and Kibana 6.5.1.
  - Tags are frozen, so it's possible that an old tag has known bugs that are fixed in newer tags.


#### Contributing

- Take a look at our branches, they are named using the Wazuh version prefix (Eg: 3.7) plus the Kibana version prefix (Eg: 6.5).
- We always have a branch pointing to the latest version of both components Wazuh and Kibana. 
- The branch 3.7-6.5 started when Wazuh 3.7.0 and Kibana 6.5.0 were released, but right now we are going to publish Kibana is at 6.5.1 so that branch is still valid (in fact, it only works with 6.5.1 now)

You should use our latest branch for contributing.