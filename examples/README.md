# @messagebird/n8n-nodes-bird example workflows

Ready-to-import workflows showing what the Bird node is for. Each one runs against real Bird operations and carries its own setup notes on the canvas.

## How to import

1. Open your n8n instance.
2. Go to **Workflows** > **New Workflow** > **More options** > **Import from File**.
3. Select the `.json` file and select **Import**.
4. Follow the **Setup Instructions** sticky note in the workflow, then add your **Bird API** credential.

Each example needs an API key from the Bird dashboard under **API keys**. The key's region prefix (`bk_eu1_…`, `bk_us1_…`) selects the API host, so no other credential configuration is needed. To run the **Bird API** credential test in n8n, grant `workspace:read` in addition to the workflow action scopes listed below.

---

## Examples

### 01: Contact form to welcome email

**File:** `01-contact-form-welcome-email.json`

An n8n form captures a mailing-list sign-up and Bird sends the welcome email straight away, addressing the subscriber by the name they gave.

**Nodes:** n8n Form Trigger → Bird (Send Email)

**Bird operations:** `email › send`

**Action scopes:** `emails:write` (plus `workspace:read` for the credential test)

---

### 02: Order shipped to SMS from a stored template

**File:** `02-order-shipped-sms-template.json`

Your order system posts to a webhook and Bird sends the shipping SMS from a template stored in Bird, so the copy and its translations live outside the workflow. The order number and tracking link are passed as template parameters.

**Nodes:** Webhook → Bird (Send SMS)

**Bird operations:** `sms › send`

**Action scopes:** `sms:write` (plus `workspace:read` for the credential test)

A stored template supplies the copy and category, so leave **Text** and **Category** empty. For a workspace-authored template, replace the placeholder **From** (`+12025550199`) with a configured workspace sender (or set **Messaging Profile ID** and remove **From**); built-in `bird_*` templates select their own sender and reject **From**.

---

### 03: Bounce and complaint handler

**File:** `03-bounce-complaint-handler.json`

Bird Trigger fires on `email.bounced` and `email.complained`. The address is added to the workspace suppression list so nothing sends to it again, and the deliverability team gets a note naming the event and the message.

**Nodes:** Bird Trigger → Bird (Add Suppression) → Bird (Send Email)

**Bird operations:** `email › send`, `suppression › add`

**Action scopes:** `webhooks:write`, `emails:write`, `email_management:write` (plus `workspace:read` for the credential test)

Before activating, replace both the placeholder **From** address (`alerts@goldcrest.example`, using a sender on a domain verified in Bird) and the **To** mailbox (`deliverability@goldcrest.example`). Activating the workflow registers the Bird webhook for you, and every delivery is verified before the workflow runs. Each event carries `type`, `timestamp`, and `data`; the address is at `data.recipient`.
