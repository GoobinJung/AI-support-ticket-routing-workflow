# AI Support Ticket Routing Workflow

An n8n workflow that uses TypeSafe's JEV model to classify campus support emails by department and priority. Tickets go to IT, Housing, or Maintenance test inboxes. Requests outside those departments, uncertain decisions, and missing classification values go to manual review.

Built as a team project for CMSC 3123 AI Technologies at Oklahoma Christian University.

## Workflow

```mermaid
flowchart TD
    A[Receive Ticket] --> B[JEV]
    B --> C[Ticket Distribution]
    C -->|0| D[IT email]
    C -->|1| E[Housing email]
    C -->|2| F[Maintenance email]
    C -->|3| G[Manual Review label]
```

| Node | Responsibility |
| --- | --- |
| Receive Ticket | Poll Gmail every minute for matching incoming tickets. |
| JEV | Send the email snippet to TypeSafe and ask separate Choice questions for department and priority. |
| Ticket Distribution | Apply fixed routing rules to JEV's structured answers. |
| IT, Housing, Maintenance | Send the classification, priority, original sender, subject, and ticket snippet to a configured test address. |
| Manual Review | Add a Gmail label to the original message in the intake mailbox. |

## Classification and routing

| Department | Examples |
| --- | --- |
| IT | Wi-Fi, computers, software, passwords, and account access. |
| Housing | Room assignments, roommates, housing applications, and residence policies. |
| Maintenance | Physical repairs, plumbing, heating, cooling, and electrical problems. |
| Other | Requests outside the three supported departments; routed to Manual Review. |

| Priority | Criteria |
| --- | --- |
| Low | General questions or non-urgent requests with little or no disruption. |
| Medium | A problem disrupting normal use that needs action, without evidence of a widespread outage or immediate security or safety risk. |
| High | A widespread service outage, or a security or safety problem requiring immediate attention. |

Manual Review is selected when either confidence is below `0.7`, a required choice or confidence is missing or invalid, or the department is Other. Confidence must be a number between `0.7` and `1` for automatic department routing, and priority must be Low, Medium, or High. The threshold is an initial project setting, not a measured accuracy guarantee.

The model chooses from fixed labels. The Switch expression determines the destination, and each department's recipient address is configured in its Gmail node.

## Stack

- n8n Community Edition, self-hosted with Docker Desktop and WSL on Windows.
- Gmail API with OAuth2 for receiving, sending, and labeling messages.
- TypeSafe JEV through an HTTP Request node.
- Endpoint: `POST https://api.typesafe.ai/v1/systemone`.
- Request model: `jev-latest`. The demonstrated responses reported `jev-1.14.0`.
- Authentication: an n8n Bearer Auth credential.

## Import and configure

The reusable workflow is [workflows/support-ticket-routing.json](workflows/support-ticket-routing.json). It is exported with automatic execution disabled, example recipient addresses, and no saved credential references or personal label IDs.

1. Start a local n8n instance. The demonstrated setup uses port `5678` and a persistent Docker volume. See the [official n8n Docker installation guide](https://docs.n8n.io/hosting/installation/docker/).
2. Download the workflow JSON and use n8n's workflow menu to import it from a file.
3. Enable Gmail API in your Google Cloud project and create a Web Application OAuth client. Add the exact OAuth redirect URL shown by n8n. For the demonstrated local setup, it is `http://localhost:5678/rest/oauth2-credential/callback`. If your Google app is in Testing, authorize the account as a test user where required.
4. Create or select a Gmail OAuth2 credential for the intake mailbox in Receive Ticket and in all four Gmail action nodes. The same mailbox sends department notifications and labels messages for manual review. Recipient inboxes do not need to connect to n8n.
5. Create a TypeSafe API key using the [official TypeSafe console](https://console.typesafe.ai/keys). Enter only the key value into n8n's Bearer Token credential field, and select that credential in JEV. Keep the key outside the workflow JSON and repository.
6. Replace `it@example.com`, `housing@example.com`, and `maintenance@example.com` in the three Send nodes with test addresses you control or are authorized to use.
7. In the intake Gmail account, create a label named `Manual Review`. Select that label in the Manual Review node. Gmail label IDs belong to each account, so a label must be selected again after import.
8. Test a message in each category while the workflow is unpublished. Check the model answers, output branch, recipient, and message preview before sending. Receive Ticket references in the sending and labeling nodes use the corresponding original item's data.
9. Publish the configured workflow to enable automatic polling. Send a fresh test email and check the Executions tab without manually executing nodes.

The current trigger search is:

```text
in:inbox subject:"AI-ROUTING-TEST"
```

Test messages must include `[AI-ROUTING-TEST]` in the subject and reach the intake inbox. Keep n8n and Docker running for automatic processing. Reconnect Gmail if OAuth authorization expires or is revoked. After changing the workflow, publish the updated version for the changes to affect automatic executions.

## Demonstration and observed results

These are synthetic emails used during development. The department routes were executed individually, sent successfully, and receipt was confirmed. The out-of-scope request was verified in Gmail under the Manual Review label.

| Test subject | Email snippet | Observed result | Verification |
| --- | --- | --- | --- |
| `[AI-ROUTING-TEST] Wi-Fi Issue` | I cannot connect my laptop to the campus Wi-Fi. | IT / Medium | Individual node execution and recipient receipt confirmed. |
| `[AI-ROUTING-TEST] Housing Room Change` | I have a question about my room assignment for next semester. How can I request a room change? | Housing / Low | Individual node execution and recipient receipt confirmed. |
| `[AI-ROUTING-TEST] Maintenance Water Leak` | A broken pipe is flooding the dorm hallway, and water is reaching electrical outlets. Immediate maintenance assistance is needed. | Maintenance / High | Individual node execution and recipient receipt confirmed. |
| `[AI-ROUTING-TEST] Bookstore Hours` | What time does the campus bookstore open on Saturdays? | Other / Low; Manual Review | Original message's label application confirmed in Gmail. |

A further email titled `[AI-ROUTING-TEST] Unable to Sign In to Campus Email`, with the body `I cannot sign in to my campus email account. My password is being rejected.`, triggered a successful complete automatic execution through the IT branch. The recipient confirmed receipt. The recorded workflow execution took 907 ms; this excludes the polling delay before the email was detected.

These examples demonstrate the tested cases; they are not an accuracy benchmark. Low-confidence and missing-value routing conditions are implemented but were not separately exercised in the live demonstration. The other branches were verified through individual node executions rather than separate complete automatic runs.

During preparation of this public export, the unchanged Switch expression also passed 13 offline checks covering all four destinations, low department or priority confidence, the exact `0.7` boundary, missing answers, missing priority or confidence, invalid choices, and an invalid confidence type. These checks evaluate routing logic with supplied structured answers; they do not test JEV's classification accuracy or Gmail delivery.

## Limitations and risks

- Classification and forwarded content use the Gmail `snippet`, not the complete email body or attachments. Important context can be truncated. The original subject is forwarded but is not part of the current JEV classification input.
- JEV receives the email snippet. The destination mailbox receives the sender, subject, snippet, department, and priority. Use synthetic test data for this prototype.
- Incorrect high-confidence decisions can still send a ticket to the wrong department or assign an unsuitable priority. Manual review thresholds do not eliminate this risk.
- Email text may contain misleading statements or attempts to influence the classifier. Fixed categories and recipient addresses limit the possible destinations, but prompt-injection resistance has not been demonstrated.
- API, network, or credential failures can stop an execution. There is no separate error notification or persistent retry queue in this workflow.
- The prototype is not an emergency response service. It depends on polling, the local computer, Docker, credentials, and external services.

Future improvements include full-body processing, broader labeled test data, threshold evaluation, targeted adversarial tests, error alerts, and a record of each routing decision and human correction.

## References

- [TypeSafe Quick Start](https://docs.typesafe.ai/introduction/quickstart)
- [TypeSafe Choice questions](https://docs.typesafe.ai/primitives/choice)
- [TypeSafe System One API](https://docs.typesafe.ai/api/system-one)
- [n8n Gmail Trigger](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.gmailtrigger/)
- [n8n Gmail operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/message-operations/)
- [n8n workflow import and export](https://docs.n8n.io/workflows/export-import/)
- [n8n saving and publishing](https://docs.n8n.io/workflows/publish/)
