# Lab 7: Monitoring and alerts (OLY-008)

**Domain:** 5. Monitor and maintain Azure resources

## Scenario
Security wants to know who deleted what in a finance storage account. IT wants an email when storage traffic spikes and when anyone deletes a network security group. Nobody should be paged during planned maintenance.

## What I built
- A Log Analytics workspace and a **diagnostic setting** sending blob resource logs (read, write, delete) and transaction metrics to it
- A Metrics explorer chart of Transactions, split by API name
- KQL queries on `StorageBlobLogs`: operation counts, and the delete with its caller IP and status
- An **action group**, a **metric alert** (Transactions > 20 in 5 minutes) and an **Activity log alert** (Delete Network Security Group)
- An **alert processing rule** that suppresses notifications

## What I learned
- Platform metrics are automatic. Resource logs exist only after you create a diagnostic setting, and only from that point on.
- The Activity log records control-plane operations (create, update, delete of resources), not data-plane ones like blob uploads. It keeps 90 days by default; a diagnostic setting keeps it longer.
- The alert rule decides whether to fire. An alert processing rule can suppress or add notifications afterwards. The action group delivers them.
- Role-based email goes to the role holder's Entra email, which may not be a real mailbox. Use the action group's Test button.
- One delete writes several Activity log events, so filter alerts on Status = Succeeded.
- Reading KQL: `where` filters rows, `summarize ... by` groups and counts, `project` keeps only the columns you list.
