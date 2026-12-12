# Organization Settings: Secrets and Network

![The Secrets area for Demo Org on the LLMs tab, with Services and Environment Variables tabs, an Add LLM button, and an empty table of Name and Key columns reading "No LLM keys found"](../images/organization-settings/secrets.webp)

## Overview

**Secrets** holds keys from other services, such as OpenAI or Stripe, that ibl.ai and your agents use.

**Network** manages the networks available to agents' virtual machines. Both sit in the **Integrations** group of the [organization settings panel](overview.md), next to **API**.

Open Secrets from the **Secrets** icon in the sidebar footer, or from the panel. Open Network from the panel.

Secrets has three tabs: **LLMs**, **Services**, and **Environment Variables**.

## Target Audience

**Administrator**

## Features

#### LLMs
Add a key from an AI company, such as OpenAI or Anthropic, so your agents can answer using its models. Click **Add LLM**. Agents never see the key itself. The fields are described in [LLM Integrations](../../os/organization-settings/integrations-llms.md).

#### Services
Keys for other services, for example payment providers.

#### Environment Variables
Give an agent a key it can use by name, like `ACME_API_KEY`, without ever seeing it. The real key is only sent to the addresses you allow. Turn one on for an agent on its **Sandbox** tab. See [Agent Settings: Sandbox](../../os/agent-settings/sandbox.md).

#### Network
![The Network area with an explanation of Ephemeral Virtual Machine networks, an Add Network button, and an empty table with Name, Allowed Hosts, Description, Updated, and Actions columns](../images/organization-settings/network.webp)

Agents with **Ephemeral Virtual Machine** turned on run code on their own computer, with no internet access unless you allow it. A network is a reusable list of the addresses such a computer may reach.

Click **Add Network** to create one. Each network has a name, allowed hosts, a description, and the date it was last updated.

Pick a network for an agent on its **Sandbox** tab, under **Custom Allowlist**. See also [Virtual Machine](../../os/organization-settings/virtual-machine.md).

## How to Use

#### Step 1: Connect a model provider
Open **Secrets**, stay on **LLMs**, and click **Add LLM** to add your provider's key.

#### Step 2: Give an agent a key by name
On **Environment Variables**, add the key under the name the agent's code will use. Then turn it on for the agent on its **Sandbox** tab.

#### Step 3: Let an agent's virtual machine reach an address
Open **Network**, click **Add Network**, and list the allowed hosts. Then pick that network on the agent's **Sandbox** tab, under **Custom Allowlist**.
