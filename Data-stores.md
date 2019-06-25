The app uses the following data stores:
1. Azure Storage Account
    - [Blob] Temporary storage for list data
    - [Table] List information
    - [Table] Graph token for refreshing list data
1. Azure Search service list item index, created and maintained by the QnAMaker cognitive service.
1. Application Insights

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

## Storage account

### KBInfo table

The **KBInfo** table stores data about the SharePoint lists that can be searched using the messaging extension.

| Column        | Description
| ---           | ---
| RowKey        | The knowledge base ID
| KBName        | The name of the knowledge base
| QuestionField | The column name and display name of the list column to be searched
| AnswerFields  | The list of fields to include in the result
| RefreshFrequencyInHours | How frequently the list data should be refreshed, in hours
| SharePointListId | The SharePoint list ID, suitable for use in Graph calls
| SharePointSiteId | The SharePoint site ID, suitable for use in Graph calls
| SharePointUrl | The URL of the SharePoint list
| LastRefreshAttemptDateTime | The UTC timestamp of the last attempt to refresh the knowledge base
| LastRefreshAttemptError    | If the last refresh attempt failed, contains the associated error message; else, an empty string
| LastRefreshDateTime        | The UTC timestamp of the last time the knowledge base was successfully refreshed with data from the SharePoint list

### Token table

The **Token** table stores the encrypted token that the application uses to get the SharePoint list data via Microsoft Graph.

| Value             | Description
| ---               | ---
| AccessToken       | The last access token
| RefreshToken      | The refresh token that will be used to get a new token when the current access token expires
| ExpiryDateTime    | The UTC date and time when the token in `AccessToken` expires
| Scopes            | The scopes used when the token was acquired
| UserPrincipalName | The user principal name of the account associated with the token

The access and refresh tokens are encrypted with AES encryption, using a 32-byte key derived from the value in the `TokenEncryptionKey` app service setting. Like all values stored in an Azure Storage Account, the encrypted values are also encrypted at rest.

**IMPORTANT NOTE**: The application makes Graph calls in the context of a designated user (i.e., it uses delegated permissions). This user must have access to all of the SharePoint lists to be searched. Once the list is indexed, all users in the tenant who have access to the List Search app will be able to search the list and see the designated "answer" fields. Thus, List Search is best suited for company-wide data like glossaries, directories, FAQs, and support information.

### Blob container

The data from the SharePoint list is first staged into a set of JSON files before it is sent to QnAMaker. These files are named with random GUIDs and placed in a blob container that allows anonymous access to the files themselves (as required by QnAMaker). The blob container does not allow anonymous listing of its contained blobs. The JSON files are temporary, and are deleted right after the QnAMaker knowledgebase is updated.

## Application Insights

See [Telemetry](Telemetry)
