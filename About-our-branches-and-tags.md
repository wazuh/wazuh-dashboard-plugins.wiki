### Branches

- The [master](https://github.com/wazuh/wazuh-kibana-app/tree/master) branch has the latest -**not yet released**- changes. It's not necessarily broken but you have no warranty about it.
- Numbered branches such [4.4](https://github.com/wazuh/wazuh-kibana-app/tree/4.4) are compatible with Wazuh dashboard and have the last patch version released.
- Numbered branches such [4.4-7.10](https://github.com/wazuh/wazuh-kibana-app/tree/4.4-7.10) are compatible with Kibana (7.10.x) and have the last patch version released.
- Numbered branches such [4.4-7.16](https://github.com/wazuh/wazuh-kibana-app/tree/4.4-7.10) are compatible with Kibana (7.16.x and 7.17.x) and have the last patch version released.
- Numbered branches such `4.4.5` are development branches for Wazuh dashboard. They are removed when the related tag is created and the version is released.
- Numbered branches such `4.4.5-7.10` are development branches for Kibana 7.10.x. They are removed when the related tag is created and the version is released.
- Numbered branches such `4.4.5-7.16` are development branches for Kibana 7.16.x and 7.17.x. They are removed when the related tag is created and the version is released.

Legacy:
- The [stable](https://github.com/wazuh/wazuh-kibana-app/tree/stable) branch has the latest **stable** changes. It also has the same code as the latest released package.
- Branches with the suffix `-wzd` are for the Wazuh dashboard such as [4.3-1.2-wzd](https://github.com/wazuh/wazuh-kibana-app/tree/4.3-1.2-wzd). For 4.3-1.2-wzd, 4.3 is the Wazuh version (4.3.x) and 1.2 is the OpenSearch Dashboards version (1.2.x) that is based on the Wazuh dashboard.
- Numbered branches such [3.7-6.5](https://github.com/wazuh/wazuh-kibana-app/tree/3.7-6.5), [3.7-6.4](https://github.com/wazuh/wazuh-kibana-app/tree/3.7-6.4)... are usually stable branches but you have no warranty about them. For 3.7-6.5, 3.7 is the Wazuh version (3.7.x) and 6.5 is the Kibana version (6.5.x)

### Tags

Tags are frozen, so it's possible that an old tag has known bugs that are fixed in newer tags.

- Kibana: All our tags such as [v3.7.0-6.5.1](https://github.com/wazuh/wazuh-kibana-app/tree/v3.7.1-6.5.1) are **stable** if they are used with the right versions (Wazuh, Elastic). Each tag provides the code for all our packages, this means that our tag [v3.7.0-6.5.1](https://github.com/wazuh/wazuh-kibana-app/tree/v3.7.1-6.5.1) has the same code as our package for Wazuh 3.7.0 and Kibana 6.5.1.
- Wazuh dashboard appeared on `4.3.0`:
  - Tags such as [v4.3.0-1.2.0-wzd](https://github.com/wazuh/wazuh-dashboard-plugins/tree/v4.3.0-1.2.0-wzd) are **stable** for Wazuh dashboard. Format: `v{wazuh_version}-{opensearch_dashboards_version}-wzd`.
  - Tags such as [v4.3.7-1.2.0](https://github.com/wazuh/wazuh-dashboard-plugins/tree/v4.3.7-1.2.0) or [v4.5.4-2.6.0](https://github.com/wazuh/wazuh-dashboard-plugins/tree/v4.5.4-2.6.0) are **stable** for Wazuh dashboard. Format: `v{wazuh_version}-{opensearch_dashboards_version}`.
  - From 4.9.0 onwards, the tags only use the Wazuh version to match with the rest of Wazuh components. Example `v4.9.0`.


#### Contributing

- Take a look at our branches, they are named using the Wazuh version prefix (Eg: 3.7) plus the Kibana version prefix (Eg: 6.5).
- We always have a branch pointing to the latest version of both components Wazuh and Kibana. 
- The branch 3.7-6.5 started when Wazuh 3.7.0 and Kibana 6.5.0 were released, but right now we are going to publish Kibana is at 6.5.1 so that branch is still valid (in fact, it only works with 6.5.1 now)

You should use our latest branch for contributing.