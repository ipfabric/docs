---
description: Administrator guide for connecting Microsoft 365 Copilot to the IP Fabric MCP server through Azure Relay, without inbound access to the appliance.
---

# Connect Microsoft 365 Copilot to IP Fabric

This guide is for administrators. It creates an agent in Microsoft 365 Copilot Chat that answers
network questions from your IP Fabric appliance. The appliance stays private. It needs no inbound
firewall rule and no public address.

Each user connects with their own [API token](../api_tokens.md). The appliance checks that token on
every read of network data, so users see only what their token allows. This setup does not use the
[browser sign-in](../mcp.md#sign-in-with-oauth) of the desktop clients.

When the agent works, send your users the [user guide](user_guide.md).

!!! warning "Complex Configuration"

    This setup spans Azure, Power Platform, and the IP Fabric appliance. You create and manage the
    Azure and Microsoft 365 resources in your own tenants. Microsoft updates its portals often, so
    labels can differ from this guide. The steps were last verified in December 2026.

## Why Microsoft 365 Copilot Needs a Relay

MCP clients such as Claude Desktop and Claude Code run on the user's computer. That computer is
already inside your network or on your VPN, so the client connects directly to the appliance.
[IP Fabric MCP Server](../mcp.md) covers those clients.

Microsoft 365 Copilot runs in the Microsoft cloud, and its servers cannot reach an appliance in a
private network. Azure Relay connects the two. The appliance opens an outbound connection to Azure,
and requests from Microsoft 365 Copilot travel back over that connection. The setup therefore has
steps in Azure, on the appliance, and in Power Platform.

## How It Works

```mermaid
flowchart TB
  subgraph cloud ["Microsoft cloud"]
    direction LR
    chat["Microsoft 365 Copilot Chat"] --> agent["Copilot Studio agent"]
    agent --> connector["Custom connector"]
    connector --> relay["Azure Relay Hybrid Connection"]
  end
  subgraph appliance ["IP Fabric appliance"]
    direction LR
    listener["azbridge listener"] --> nginx["nginx site on 127.0.0.1:19791"]
    nginx --> mcp["IP Fabric MCP server"]
  end
  cloud -- "requests travel over the outbound connection of the listener" --> appliance
```

The custom connector adds two headers to each request:

- `Authorization: Bearer <API token>` carries the user's own IP Fabric API token.
- `ServiceBusAuthorization` carries a shared access signature (SAS) token for Azure Relay. The
  agent maker sets it once.

The `azbridge` listener forwards each request to a dedicated nginx site on the appliance. The nginx
site does two things:

- It drops the `Keep-Alive` response header of the MCP server. Copilot Studio fails to list the
  tools when that header comes back through Azure Relay.
- It answers `404` for every path except `/mcp` and `/mcp/`. Do not point the listener at the
  appliance's own web port.

## Limitations

- Use one Hybrid Connection and one Send policy for each appliance.
- Everyone who can edit the agent can read the SAS token. See [Add the MCP Tool](#add-the-mcp-tool).
- You cannot use the MCP wizard in Copilot Studio. You build the connector by hand, and you cannot
  rename it later.
- A change to the tool input can take an hour to reach all users.
- The MCP server caches the permissions of an API token for five minutes. A new permission can
  take that long to work.

## Prerequisites

- An IP Fabric appliance, version `8.3` or later, with the
  [MCP server enabled](../mcp.md#step-1-enable-the-mcp-server-in-ip-fabric). The appliance needs
  outbound HTTPS access to Azure Relay and to Microsoft Entra ID.
- An Azure subscription for Azure Relay. It can be in a different Microsoft Entra tenant than your
  users.
- A Power Platform environment with Dataverse and Copilot Studio, in the Microsoft 365 tenant of
  your users. Only administrators who may know the SAS token should manage this environment.
- A Microsoft Entra security group for the users.
- Microsoft 365 Copilot Chat for the users.

Note these values as you go. The steps use them.

| Placeholder                           | Example                                         | Set In |
|---------------------------------------|-------------------------------------------------|--------|
| `<relay-namespace>`                   | `contoso-ipf-relay`                             | Step 1 |
| `<hybrid-connection>`                 | `ipf-appliance-1`                               | Step 1 |
| `<relay-tenant-id>`                   | The ID of the tenant that holds Azure Relay     | Step 1 |
| `<listener-client-id>`                | The client ID of the listener application       | Step 1 |
| `<environment>`                       | Your Power Platform environment                 | Step 3 |
| `<user-group>`                        | `sg-ipfabric-copilot-users`                     | Step 3 |
| `<agent name>` and `<connector name>` | `IP Fabric` and `IP Fabric MCP via Azure Relay` | Step 3 |

The setup uses three secrets. Store each one in your password manager.

| Secret                          | Created In                                           | Used In                                                    |
|---------------------------------|------------------------------------------------------|------------------------------------------------------------|
| Listener client secret          | Step 1                                               | The appliance, Step 2                                      |
| Send-only SAS token             | Step 1                                               | The Copilot Studio tool, Step 3                            |
| Each user's IP Fabric API token | IP Fabric, by the user or an IP Fabric administrator | The user's connection, see the [user guide](user_guide.md) |

## Step 1 -- Create the Azure Relay Resources

Do this step as the Azure administrator. Azure Relay can send a request to any listener on a Hybrid
Connection, so use one Hybrid Connection and one Send policy for each appliance.

1. Create a Relay namespace `<relay-namespace>` in a region close to the appliance.
2. In the namespace, create a Hybrid Connection `<hybrid-connection>`. Use only letters, digits,
   hyphens, and underscores in the name. Keep **Requires Client Authorization** enabled.
3. On the Hybrid Connection, add a shared access policy with **Send** only, for example `send-only`.
4. Generate a SAS token for that policy with an expiry date. Use the method in
   [Azure Relay authentication and authorization](https://learn.microsoft.com/en-us/azure/azure-relay/relay-authentication-and-authorization).
   The token is one line that starts with `SharedAccessSignature sr=`. Store the token, its expiry
   date, and the key that signed it, primary or secondary.
5. In Microsoft Entra ID, register an application for the listener, for example
   `app-relay-listener`. Create a client secret for it. Store the secret value and its expiry date.
   Note `<listener-client-id>` and `<relay-tenant-id>`.
6. On the Hybrid Connection, assign the **Azure Relay Listener** role to the listener application.
   Scope the assignment to the Hybrid Connection, not to the namespace.

## Step 2 -- Install the Listener on the Appliance

Run the commands in this step as `root`, once for each appliance. They install `azbridge`, a
loopback nginx site, and a systemd service. The service starts `azbridge` at boot, supplies its
Azure Relay credential, and restarts it if it exits.

--8<-- "snippets/cli_root_access.md"

!!! warning "After an IP Fabric Upgrade"

    An IP Fabric upgrade can change the nginx configuration on the appliance. After every upgrade,
    repeat the `curl` checks in [Install the Listener Files](#install-the-listener-files) and the
    checks in [Start and Verify the Listener](#start-and-verify-the-listener).

### Install the Listener Files

1. Download
   [`azbridge.0.16.1.linux-x64.tar.gz`](https://github.com/ipfabric/azure-relay-bridge/releases/download/v0.16.1-ipfabric.1/azbridge.0.16.1.linux-x64.tar.gz),
   the IP Fabric build of `azbridge`. Verify that its SHA-256 checksum is
   `4992f4c646f3c5a19e22bda492e822dd4b2174b117f8e13a47560fef1473d6d6`.
2. Download the [nginx site](relay_listener/zz-ipf-mcp-relay), the
   [listener launcher](relay_listener/start-listener), and the
   [systemd service](relay_listener/ipf-mcp-relay.service).
3. Copy the archive and the three files to one directory on the appliance.

??? note "Contents of the Three Files"

    ```nginx title="zz-ipf-mcp-relay"
    --8<-- "docs/IP_Fabric_Settings/integration/Microsoft_365_Copilot/relay_listener/zz-ipf-mcp-relay"
    ```

    ```sh title="start-listener"
    --8<-- "docs/IP_Fabric_Settings/integration/Microsoft_365_Copilot/relay_listener/start-listener"
    ```

    ```ini title="ipf-mcp-relay.service"
    --8<-- "docs/IP_Fabric_Settings/integration/Microsoft_365_Copilot/relay_listener/ipf-mcp-relay.service"
    ```

Run the next commands from that directory. First, run `ss -lntp` and verify that the MCP server
listens on port `9788`. If it uses another port, update both `proxy_pass` lines in
`zz-ipf-mcp-relay`.

```bash
install -d -m 0755 /opt/azbridge
tar --no-same-owner -xzf azbridge.0.16.1.linux-x64.tar.gz -C /opt/azbridge
chmod 0755 /opt/azbridge/azbridge
ln -sfn /opt/azbridge/azbridge /usr/local/bin/azbridge
azbridge --help
install -D -m 0755 start-listener /opt/ipf-mcp-relay/start-listener
install -m 0644 ipf-mcp-relay.service /etc/systemd/system/ipf-mcp-relay.service
install -m 0644 zz-ipf-mcp-relay /etc/nginx/sites-enabled/zz-ipf-mcp-relay
nginx -t && systemctl reload nginx
```

`azbridge --help` prints its options. The final line about a missing `-L` or `-T` forwarder is
expected.

Verify the nginx site with two requests. Expect `401` or `200` for the MCP request, and `404` for
the root path. The MCP server answers `401` only when its
[browser sign-in](../mcp.md#sign-in-with-oauth) is enabled.

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"0"}}}' http://127.0.0.1:19791/mcp
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:19791/
```

### Configure the Relay Connection

Replace the four placeholders with your Azure values from Step 1.

```bash
install -d -m 0755 /etc/ipf-mcp-relay
printf 'AZURE_TENANT_ID=%s\nRELAY_HOST=%s\nRELAY_CONNECTION=%s\n' '<relay-tenant-id>' '<relay-namespace>.servicebus.windows.net' '<hybrid-connection>' > /etc/ipf-mcp-relay/relay.env
install -m 0600 /dev/null /etc/ipf-mcp-relay/client.env
printf 'AZURE_CLIENT_ID=%s\n' '<listener-client-id>' > /etc/ipf-mcp-relay/client.env
```

Run the next command and paste the client secret of the listener application at the prompt. The
command hides your input and encrypts the secret for this appliance.

```bash
install -d -m 0700 /etc/credstore.encrypted
bash -c 'set -eu -o pipefail; IFS= read -r -s -p "Listener client secret: " s; echo; [ -n "$s" ] || exit 1; printf "%s" "$s" | systemd-creds encrypt --with-key=host --name=listener-secret - /etc/credstore.encrypted/ipf-mcp-relay-secret'
```

### Start and Verify the Listener

Enable the service and start it.

```bash
systemctl daemon-reload
systemctl enable --now ipf-mcp-relay.service
```

Allow about 15 seconds for startup. Then verify that the service is `active (running)` and that its
process has an established connection to Azure Relay on TCP port 443.

```bash
systemctl status ipf-mcp-relay.service
ss -tnp state established '( dport = :443 )' | grep "pid=$(systemctl show -p MainPID --value ipf-mcp-relay.service),"
```

## Step 3 -- Build the Agent in Copilot Studio

### Allow the Connector

As the Power Platform administrator, ensure that the data policy of `<environment>` allows custom
connectors to `<relay-namespace>.servicebus.windows.net`.

### Create the Custom Connector

Build the connector by hand in Power Automate. The MCP wizard in Copilot Studio cannot add the
`Bearer` prefix that the IP Fabric MCP server needs.

1. In Power Automate, select `<environment>`, then navigate to
   **Custom connectors --> New custom connector --> Create from blank**. Enter `<connector name>`
   as the name. You cannot change the name later.
2. On **General**, set **Scheme** to `HTTPS`, **Host** to
   `<relay-namespace>.servicebus.windows.net`, and **Base URL** to `/`.
3. On **Security**, select **API Key**. Set **Parameter label** to `Personal IP Fabric API key`,
   **Parameter name** to `Authorization`, and **Parameter location** to `Header`. Users see the
   label as the name of the field for their API token.

    ![Security page of the custom connector with API Key authentication](../../../images/settings/integration/microsoft-365-copilot/settings-integration-microsoft-365-copilot_connector-security.webp)

4. On **Definition**, enable **Swagger editor** and replace the text with this definition. Replace
   the two placeholders.

    ```yaml
    swagger: '2.0'
    info:
      title: IP Fabric MCP via Azure Relay
      description: IP Fabric MCP server reached through Azure Relay. Each user connects with a personal IP Fabric API key.
      version: '1.0'
    host: <relay-namespace>.servicebus.windows.net
    basePath: /
    schemes:
      - https
    paths:
      /<hybrid-connection>:
        post:
          summary: IP Fabric MCP
          description: IP Fabric MCP server over Azure Relay.
          operationId: InvokeServer
          x-ms-agentic-protocol: mcp-streamable-1.0
          parameters:
            - name: ServiceBusAuthorization
              in: header
              type: string
              required: false
              description: Azure Relay sender credential. Set by the agent maker.
          responses:
            '200':
              description: Immediate Response
          security:
            - api_key: []
    security:
      - api_key: []
    securityDefinitions:
      api_key:
        type: apiKey
        in: header
        name: Authorization
    ```

5. Disable **Swagger editor**. Under **Policies**, add two policies with the **Set HTTP header**
   template. For both, leave **Operations** empty, set **Action if header exists** to `override`,
   and set **Run policy on** to `Request`.

    | Name                | Header Name     | Header Value                              |
    |---------------------|-----------------|-------------------------------------------|
    | `Set Authorization` | `Authorization` | `Bearer @connectionParameters('api_key')` |
    | `Set Accept`        | `Accept`        | `application/json, text/event-stream`     |

    ![Policy details of the Set Authorization policy](../../../images/settings/integration/microsoft-365-copilot/settings-integration-microsoft-365-copilot_connector-set-authorization-policy.webp){ width="420" }

6. Click **Create connector**.

After a later update of the connector, wait about five minutes. Copilot Studio may not list the
connector right after an update, and the first connection form may display
`Failed to load connector information`. Click **Retry** to reload the form.

### Create the Agent

1. In Copilot Studio, open `<environment>` and navigate to
   **Agents --> More create options --> Agent, Standard**. Enter `<agent name>` as the name.
2. On **Overview**, click **Edit** next to **Instructions**, enter the instructions, and click
   **Save**. For example:

    ```text
    You answer questions about the network by calling the IP Fabric MCP tools. For every result, say which snapshot it came from. If a tool call fails or data cannot be retrieved, say so and show the exact error text. Never guess values and never reuse results from an earlier chat.
    ```

### Add the MCP Tool

1. On **Tools**, click **Add a tool**. Select the **Model Context Protocol** filter, search for
   `<connector name>`, and select it.
2. Next to **Connection**, select **Not connected**, then **Create new connection**. Enter your own
   IP Fabric API token in **Personal IP Fabric API key**, without the `Bearer` prefix, and click
   **Create**.
3. Click **Add**. Keep only one MCP tool for this server on the agent.
4. Open the tool. Under **Additional details**, verify that **Credentials to use** is
   **End user credentials**. With maker-provided credentials, every user would act with your token.
5. Under **Inputs**, click **Add input** and select `ServiceBusAuthorization`. Paste the Send-only
   SAS token from Step 1 into **Value**, as one line.
6. Click **Save** and reload the page. The **Tools** section now lists the IP Fabric tools, for
   example `ipf_api_endpoint_search`. Until you save the token, it displays
   `Connector request failed`.

!!! danger "Editors Can Read the SAS Token"

    The SAS token is part of the agent definition. Everyone who can edit the agent can read it on
    this page. Anyone who can read the agent's components in the environment can probably read it
    too. Keep the list of editors short, and treat exports of the agent as secrets.

### Give Users Access to the Environment

Sharing the agent and sharing the connector are separate tasks, and each user also needs a security
role. Complete this section before you share the agent.

1. As the environment administrator, open the Power Platform admin center and navigate to
   `<environment>`, then **Settings --> Users + permissions --> Teams**. Click **Create team** and
   select the **Microsoft Entra ID Security Group** team type for `<user-group>`.
2. Assign the team a security role that includes the `ChatBotReaders` privilege.
   **Environment Maker** works, but it also lets users build agents.

### Publish and Share the Agent

1. Click **Publish**.
2. On **Channels**, select **Microsoft 365 and Microsoft Teams**, keep
   **Make agent available in Microsoft 365 Copilot** selected, and click **Add channel**.

    ![Microsoft 365 channel with Make agent available in Microsoft 365 Copilot selected](../../../images/settings/integration/microsoft-365-copilot/settings-integration-microsoft-365-copilot_agent-microsoft-365-channel.webp){ width="360" }

3. Click **Availability options**, then **Manage sharing**. Add `<user-group>`, keep
   **End user access** as the only permission, and click **Share**.
4. Under **Availability options**, copy the agent link for Microsoft 365 Copilot. It has the form
   `https://m365.cloud.microsoft/chat/?titleId=<title ID>`. Users open the agent with this link.

Publish again after every change to the tool input.

### Share the Connector

Sharing the agent does not share the connector. Without access to the connector, a user who is not
a maker cannot create a connection. Azure Relay needs no change for a new user.

1. In Power Automate, open **Custom connectors** in `<environment>`. Open the **...** menu of
   `<connector name>` and select **Invite another user**.
2. Add `<user-group>`, keep **Can view**, and click **Save**. Expect `Success`.

For a few users, you can instead share the connector with each user by name, with **Can view**.
Each new user then needs a new share.

## Step 4 -- Verify the End-to-End Path

1. Open the agent link, click **Add**, then **Open**. The message box reads `Message <agent name>`.
2. Send this prompt:

    ```text
    Use ipf_api_endpoint_invoke to call GET /users/me on IP Fabric and show me the username and the scope or roles it returns. If the tool fails, show the exact error text.
    ```

3. Expect an answer with status `200` and your username. If a card asks you to connect first,
   follow the [user guide](user_guide.md).

Then ask one user who is not a maker to follow the user guide.

## Operations

### Add a User

1. Add the user to `<user-group>`.
2. If you share the connector by name, share it with the new user.
3. Send the user the agent link and the [user guide](user_guide.md).

### Remove a User

1. Remove the user from `<user-group>`.
2. Revoke the user's API token in IP Fabric, or ask the user to revoke it. The token then stops
   working in every client.

### Renew the SAS Token

Renew the token before it expires.

1. Generate the new token with the other key of the same policy. If the primary key signed the old
   token, sign the new token with the secondary key.
2. Paste the new token into the `ServiceBusAuthorization` tool input, save, and publish.
3. Wait at least one hour for the change to reach all users. Ask users to start a new chat.
4. Regenerate only the key that signed the old token. The old token then stops working.

### Renew the Listener Secret

Renew the secret before it expires. With an expired secret, the listener cannot sign in, and the
service stops after three failed starts.

1. In Microsoft Entra ID, create a new client secret for the listener application.
2. On the appliance, move the old credential aside:

    ```bash
    mv /etc/credstore.encrypted/ipf-mcp-relay-secret /root/ipf-mcp-relay-secret.old
    ```

3. Run the secret command in [Configure the Relay Connection](#configure-the-relay-connection)
   again.
4. Reset the start limit and restart the service. Then repeat the checks in
   [Start and Verify the Listener](#start-and-verify-the-listener).

    ```bash
    systemctl reset-failed ipf-mcp-relay.service
    systemctl restart ipf-mcp-relay.service
    ```

5. Delete the old client secret in Microsoft Entra ID, and delete
   `/root/ipf-mcp-relay-secret.old`.

## Troubleshooting

| Symptom | Cause | Solution |
|---|---|---|
| A request to the Relay URL answers `There are no listeners connected for the endpoint`. | The listener is not running. | Run `systemctl status ipf-mcp-relay.service` and check the journal. Fix the cause, then run `systemctl reset-failed ipf-mcp-relay.service` and start the service. |
| The tool page in Copilot Studio displays `Connector request failed`. | The `ServiceBusAuthorization` input has no valid SAS token, or the listener is down. | Paste the token again as one line, save, and reload. Then verify the listener. |
| A user gets `Failed to load connector information` after **Create new connection**, or sees the connector under a name that starts with `shared_`. | The connector is not shared with the user. | [Share the connector](#share-the-connector). |
| The connector share fails with `... does not exist in Dataverse`. | The group has no team in the environment. | [Add the group as a team](#give-users-access-to-the-environment). |
| The connection form asks for `api_key`. | The **Parameter label** of the connector is not set. | Set it to `Personal IP Fabric API key` and update the connector. |
| The connector is missing from the tool search. | The connector was updated a moment ago. | Wait about five minutes and search again. |
| nginx answers `404` to `POST /mcp/`. | The nginx site has only the `/mcp` location. | Install the nginx site from [Install the Listener Files](#install-the-listener-files). It handles both paths. |
| The chat answers as plain Microsoft 365 Copilot. | The chat is not an agent chat. | Open the agent link again. The message box must name the agent. |

## Security Considerations

- The SAS token admits callers to the Hybrid Connection. With it alone, a caller can list the tools
  and read the API endpoint descriptions. Reading network data needs a valid API token, because
  the appliance checks the token on every read.
- Users who can edit the agent can read the SAS token. Keep that group small. Microsoft recommends
  a secret environment variable backed by Azure Key Vault for such values. Use one if you can.
- Each answer runs with the rights of the user's own API token. Issue tokens with a read-only role.
  Users enter their token only in the connection form, never in a chat message.
- The appliance keeps its inbound firewall closed. The listener only connects out.
