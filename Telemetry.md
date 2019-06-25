The messaging extension and configuration apps log telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to the Application Insights blade of the Azure App Service to view basic telemetry about your services, such as requests, failures, and dependency errors.

The Messaging Extension also integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).

## Events logged

`Activity` event (logged by Bot Framework):
* Basic activity info: `ActivityId`, `ActivityType`, `Event Name`
* Basic user info: `From ID`

`UserActivity` event:
* Basic activity info: `ActivityId`, `ActivityType`, `ActivityName`
* Basic user info: `UserAadObjectId`
* Context of how it was invoked: `ConversationType`, `TeamId`, `SourceName`
* Client app information: `Locale`, `Platform` 

`KnowledgeBaseRefreshSuccess` event, logged when a knowledge base is refreshed successfully:

| Property          | Description
| ---               | ---
| KnowledgeBaseId   | The knowledge base ID

`KnowledgeBaseRefreshSuccess` event, logged when an error occurs while refreshing a knowledge base:

| Property              | Description
| ---                   | ---
| KnowledgeBaseId       | The knowledge base ID
| LastRefreshDateTime   | The date and time (UTC) when the KB was last refreshed successfully
| ErrorMessage          | The error message associated with the current refresh attempt
| CorrelationId         | Correlation GUID that can be used to get the logs for this refresh attempt
