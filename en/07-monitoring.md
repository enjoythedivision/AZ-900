# AZ-900 | Monitoring and troubleshooting

## Monitoring

| Question | Tool |
| --- | --- |
| Which VMs could we downsize to save money? | Azure Advisor |
| Is an Azure incident or planned maintenance affecting our subscriptions? | Azure Service Health |
| Where can we collect metrics and logs? | Azure Monitor |
| Which errors appeared in the logs yesterday? | Log Analytics (KQL) |
| Can we notify the team if CPU usage exceeds 90% for five minutes? | Azure Monitor alerts |
| Which database call is slowing down checkout? | Application Insights |

## Investigating a slow checkout

1. **Metric**. A number sampled over time, such as average response time. A chart shows the delay began at 10:15. An alert rule can evaluate the metric over a time window and trigger an action group that emails the team or runs automation.

2. **Trace**. Application Insights follows a request through instrumented application components. A request lasting five seconds might spend four seconds waiting for the payment provider. That is a reason to check the dependency before adding web servers.

3. **Logs**. Records include timestamps and details of individual events. In Log Analytics, query a workspace using Kusto Query Language (KQL). This example counts failed requests by HTTP result code for the last hour, assuming the workspace receives AppRequests data.

~~~kusto
AppRequests

| where TimeGenerated > ago(1h)

| where Success == false

| summarize Failures = count() by ResultCode

~~~

The first filter limits the time, the second keeps failures, and the last line groups the results. For AZ-900 focus on what Log Analytics does. The query illustrates the workflow.

## Which health page?

- **Azure Status** gives a public overview of widespread service issues.

- **Service Health** gives personalized information about incidents, planned maintenance and advisories affecting your subscriptions.

- **Resource Health** reports the state of a particular resource, such as a single VM.

- **Advisor** recommends improvements in cost, reliability, security, performance and operational excellence. A recommendation to resize an idle VM is useful even when every service is healthy.

---

[Study guide](README.md) · [30 practice questions](08-test.md)
