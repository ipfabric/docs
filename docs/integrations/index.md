---
description: This section is about the integrations available for IP Fabric.
---

# IP Fabric Integrations

!!! tip

    Please use the `main` branch when viewing on the 
    [IP Fabric Documentation Portal](https://docs.ipfabric.io/main/integrations/) for all Integrations. These 
    documents are not versioned. However, you can find versioned files in the GitLab releases.

IP Fabric's integrations streamline network management by merging with existing tools, like monitoring, automation, and
security platforms. This enhances network visibility, simplifies troubleshooting, automates tasks, and fortifies
security. These integrations foster efficient operations, proactive issue resolution, and robust protection, crucial in
the dynamic landscape of modern networking.

## Maintained Integrations

| Integration Documentation                      | Location(s)                                                                                                                                                   |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Credential Broker](https://ip-fabric.gitlab.io/integrations/ipfabric-credential-broker/) | Installed on the IP Fabric appliance from the IP Fabric APT repository.                                                                                      |
| [MCP Server](../IP_Fabric_Settings/integration/mcp.md) | Built into the IP Fabric appliance.                                                                                                                          |
| [Microsoft 365 Copilot](../IP_Fabric_Settings/integration/Microsoft_365_Copilot/index.md) | Connects to the MCP server on the IP Fabric appliance through Azure Relay.                                                                                  |
| [NetBox](https://ip-fabric.gitlab.io/integrations/ipfabric-netbox)                      | [`ipfabric-netbox` GitLab](https://gitlab.com/ip-fabric/integrations/ipfabric-netbox)<br/>[`ipfabric-netbox` PyPI](https://pypi.org/project/ipfabric-netbox/) |
| [IP Fabric Python SDK](python/index.md)        | [`python-ipfabric` GitLab](https://gitlab.com/ip-fabric/integrations/python-ipfabric)<br/>[`ipfabric` PyPI](https://pypi.org/project/ipfabric/)               |
| [ServiceNow](https://ip-fabric.gitlab.io/integrations/servicenow-graph-connector) | [`servicenow-graph-connector` GitLab](https://gitlab.com/ip-fabric/integrations/servicenow-graph-connector)<br/>IP Fabric Integration scoped application, installed from the ServiceNow Store. |
| [IP Fabric Splunk TA](https://ip-fabric.gitlab.io/integrations/splunk-ta-ip-fabric)         | [Splunkbase Add-on](https://splunkbase.splunk.com/app/6707)<br/>[`splunk-ta-ip-fabric` GitLab](https://gitlab.com/ip-fabric/integrations/splunk-ta-ip-fabric) |

## Partner-Led Integrations

| Integration Documentation                                                                                      | Location(s)                                                                                                                                                           |
|----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Ansible](https://ipfabric-ansible.readthedocs.io/en/latest/)                                                  | [`ipfabric-ansible` GitLab](https://gitlab.com/ip-fabric/integrations/ipfabric-ansible)                                                                               |
| Dynamic Attributes                                                                                             | Merged in `ipfabric` SDK in version 7.5.2. See [CLI docs](python/CLI_Tools/dynamic-attributes/index.md).                                                              |
| Grafana                                                                                                        | [`ipfabric-grafana` GitLab](https://gitlab.com/ip-fabric/integrations/ipfabric-grafana)                                                                               |
| [Infoblox](https://ip-fabric.gitlab.io/integrations/ipfabric-infoblox)                                                                                  | [`ipfabric-infoblox` GitLab](https://gitlab.com/ip-fabric/integrations/ipfabric-infoblox)<br/>[`ipfabric-infoblox` PyPI](https://pypi.org/project/ipfabric-infoblox/) |
| [Itential IP Fabric Adapter](https://www.itential.com/tech-partners/ipfabric/)                                 | [`adapter-ipfabric` GitLab](https://gitlab.com/itentialopensource/adapters/telemetry-analytics/adapter-ipfabric)                                                      |
| [Nautobot ChatOps IP Fabric](https://docs.nautobot.com/projects/chatops/en/latest/user/integrations/ipfabric/) | [`nautobot-plugin-chatops` GitHub](https://github.com/nautobot/nautobot-plugin-chatops)<br/>[`nautobot-chatops` PyPI](https://pypi.org/project/nautobot-chatops/)     |
| [Nautobot SSoT IP Fabric](https://docs.nautobot.com/projects/ssot/en/latest/user/integrations/ipfabric/)       | [`nautobot-plugin-ssot` GitHub](https://github.com/nautobot/nautobot-plugin-ssot)<br/>[`nautobot-ssot` PyPI](https://pypi.org/project/nautobot-ssot/)                 |
| [Nornir](nornir/index.md)                                                                                      | [`ipfabric_nornir` GitLab](https://gitlab.com/ip-fabric/integrations/ipfabric_nornir)<br/>[`ipfabric_nornir` PyPI](https://pypi.org/project/ipfabric_nornir/)         |
| [Postman Collection](postman/index.md)                                                                         | [IP Fabric Postman Public Workspace](https://www.postman.com/ipfabric/workspace/ip-fabric-public-workspace/overview)                                                  |
| Zabbix Template                                                                                                | [IP Fabric Zabbix Template GitLab](https://gitlab.com/ip-fabric/integrations/ip-fabric-zabbix-template)                                                               |


!!! danger

    Integrations should be installed outside of the IP Fabric VM unless the IP
    Fabric team explicitly instructs otherwise.

--8<-- "snippets/cli_root_access.md"
