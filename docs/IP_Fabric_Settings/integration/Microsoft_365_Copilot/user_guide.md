---
description: User guide for asking Microsoft 365 Copilot about your network with your own IP Fabric API token.
---

# Use IP Fabric in Microsoft 365 Copilot

You can ask an agent in Microsoft 365 Copilot Chat about your network, for example how many devices
the latest snapshot holds. The agent gets the answer from your IP Fabric appliance. It uses your
own IP Fabric API token, so you see only what your token allows.

You connect your token once. Every later chat with the agent reuses it.

## Prerequisites

- A work account with access to [Microsoft 365 Copilot Chat](https://copilot.cloud.microsoft/).
- Access to the agent and its IP Fabric connector. Your administrator grants access and gives you
  the agent name or the agent link.
- Your own read-only [API token](../api_tokens.md) for this appliance. Create it yourself, or ask
  your IP Fabric administrator for one. The role of the token determines what the agent can access.

You may need your company network or VPN to create the token. You do not need it to use the agent.

## Add the Agent

1. Sign in to Microsoft 365 Copilot Chat with your work account.
2. Open the agent in one of two ways:
    - **By link.** Open the agent link from your administrator.
    - **By name.** Under **Agents**, select **More agents & plugins** or **All agents**, depending
      on your version. Search for the agent name and select the agent. If the agent does not
      appear, ask your administrator for the link.
3. If prompted, click **Add**, then **Open**.

Verify that the message box reads `Message <agent name>`. If it reads `Message Copilot`, open the
agent again.

The agent can take a while to appear in the sidebar. Until then, open it with the agent link.

## Connect Your API Token

Do this once, when you first ask the agent a question.

1. Send a first question:

    ```text
    Use ipf_api_endpoint_invoke to call GET /users/me on IP Fabric and show me the username and the scope or roles it returns. If the tool fails, show the exact error text.
    ```

2. On the `Let's get you connected first` card, click **Open connection manager**. Your browser
   must be able to open the **Manage your connections** page.

    ![Card that asks you to connect first](../../../images/settings/integration/microsoft-365-copilot/settings-integration-microsoft-365-copilot_user-connect-card.webp)

3. Next to the IP Fabric connector, click **Connect**.
4. Click **Create new connection**. Enter your API token in **Personal IP Fabric API key**, without
   the `Bearer` prefix, and click **Create**.

    ![Connection form with the Personal IP Fabric API key field](../../../images/settings/integration/microsoft-365-copilot/settings-integration-microsoft-365-copilot_user-connection-form.webp)

5. Click **Submit** in the dialog, then **Submit** on the page. The connector now displays
   `Connected`.
6. Bookmark the page. You update your token there later.
7. Return to the chat and click **Retry** on the card.

Verify that the username and roles in the answer match the read-only token that you connected.

!!! warning

    Enter your token only in the connection form. Never paste it into a chat message.

## Change or Remove Your Token

1. Open the bookmarked **Manage your connections** page. If you have no bookmark, ask your
   administrator.
2. Update the connection with a new token, or remove the connection.

After you or your IP Fabric administrator revoke the token in IP Fabric, the agent can no longer
read data with it.

## Troubleshooting

| Symptom | Solution |
|---|---|
| `Failed to load connector information` after **Create new connection**. | Your access is not complete yet. Send the exact text to your administrator. |
| The connection page lists the connector by a long internal name that starts with `shared_`. | Your access is not complete yet. Send the name to your administrator. |
| `401 Unauthorized` or `is not callable with the provided credentials` in the answer. | Your token is wrong, expired, or deleted, or its role does not allow the request. Update the connection on your bookmarked page, or ask your IP Fabric administrator about the role. |
| The chat answers as plain Microsoft 365 Copilot and calls no tool. | Open the agent from **Agents** or with the agent link. Verify that the message box names the agent. |
