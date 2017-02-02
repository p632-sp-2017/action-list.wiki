All of these schema are preliminary and subject to change.

# Action Request

```json
{
  "actionRequestId": "123456789",
  "actionRequestCode": "A",
  "processInstanceId": "456789012",
  "requestPrincipalId": "789012345",
  "requestGroupId": "84951548",
  "dateCreated": "2017-01-01T10:15:32.456",
  "_links" : {
    "self" : {
      "href" : "https://wrkflw.apps-test.iu.edu/processInstances/456789012/actions/123456789"
    },
    "processInstance" : {
      "href" : "https://wrkflw.apps-test.iu.edu/processInstances/123456789"
    },
}
```
The `actionRequestCode` property is a single-letter code for the type of action requested that will need to be translated to human-readable request types

# Process Instance

```json
{
  "id" : "123456789",
  "title" : "Document Title",
  "processType" : "RAC.ResourcePoolRequest",
  "initiator" : "fraferna",
  "initiatorDisplayName" : "Fernandez, Francis Paul",
  "content" : "",
  "referenceId" : "456789123",
  "status" : "R",
  "created" : "2017-02-01T23:58:37-05:00",
  "lastUpdated" : "2017-02-01T23:58:44-05:00",
  "displayStatus" : "ENROUTE",
  "_links" : {
    "self" : {
      "href" : "https://wrkflw-unt.apps-test.iu.edu/processInstances/123456789"
    },
    "processInstance" : {
      "href" : "https://wrkflw-unt.apps-test.iu.edu/processInstances/123456789"
    },
    "actions" : {
      "href" : "https://wrkflw-unt.apps-test.iu.edu/processInstances/123456789/actions"
    },
    "variables" : {
      "href" : "https://wrkflw-unt.apps-test.iu.edu/processInstances/123456789/variables"
    },
    "routeLog" : {
      "href" : "https://apps-test.iu.edu/kr-unt/workflow/documents/123456789/log"
    }
  }
}
```
The `content` property is any valid JSON node (e.g., null, object, array, string, number)

# User Options

```json
{
	// Any one of these properties could be null or non-existent
	"principalId": "0001234567",
	"emailNotification": "immediate",
    "notifyPrimaryDelegation": true,
    "notifySecondaryDelegation": true,
    "openNewWindow": true,
    "showActionRequested": true,
    "showDateCreated": true,
    "showDocumentStatus": true,
    "showAppDocStatus": false,
    "showDocType": true,
	"showInitiator": true,
    "showDocTitle": true,
    "showWorkgroupRequest": true,
    "showDelegator": true,
    "showClearFyi": true,
    "pageSize": 10,
    "refreshRate": 15,
    "colorSaved": "white",
    "colorInitiated": null,
    "colorDisapproved": "red",
    "colorEnroute": "yellow",
    "colorApproved": "slate",
    "colorFinal": "tan",
    "colorDisapproveCancel": "blue",
    "colorProcessed": "purple",
    "colorException": "pink",
    "colorCanceled": "aqua", 
    "delegatorFilter": "Secondary Delegators on Action List Page",
    "useOutbox": false,
    "showDateApproved": false,
    "showCurrentNode": true,
    "primaryDelegateFilter": "Primary Delegates on Action List Page",
    "notifyAcknowledge": false,
    "notifyApprove": false,
    "notifyCompelte": false,
    "notifyFYI": false,
    "documentTypeNotificationPreferences": "",
    "documentTypeNotificationPreferenceMap": [
    	{
    		"documentTypeName": "Document Type",
    		"documentTypeNotificationPreference": "daily"
    	}
	]
}
```
* `refreshRate` is in minutes
* Valid color values include null, "aqua", "blue", "green", "orange", "pink", "purple", "red", "slate", "tan", and "white"
* `delegatorFilter` is either "Secondary Delegators on Action List Page" or "Primary Delegators only on Filter Page"
* `primaryDelegateFilter` is either "Primary Delegates on Action List Page", or "Primary Delegates only on Filter Page"