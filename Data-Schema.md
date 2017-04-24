All of these schema are preliminary and subject to change.

# Action Request
```json
{
  "id": "12345",
  "processInstanceId": "23456",
  "processType": {
    "name": "SomeProcess",
    "label": "Some Process"
  },
  "title": "Hello, world!",
  "processInstanceStatus": {
    "code": "R",
    "label": "Enroute",
  },
  "actionRequested": {
    "code": "A",
    "label": "Approve"
  },
  "initiator": "Francis Fernandez",
  "delegator": "Eric Westfall",
  "group": "ESI Developers",
  "routeNodes": [ "Manager Approval" ],
  "lastApprovedDate": "2017-02-03T11:30:00",
  "creationDate": "2017-02-03T12:00:00",
  "_links": {
    "self": {
      "href": "https://workflow.iu.edu/actions/12345"
    },
    "actionList": {
      "href": "https://workflow.iu.edu/actions"
    },
    "processInstance": {
      "href": "https://workflow.iu.edu/processInstances/23456/open"
    },
    "log": {
      "href": "https://workflow.iu.edu/processInstances/23456/log"
    },
    "initiator": {
      "href": "https://people.iu.edu/fraferna"
    },
  }
}
```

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

# Preferences

```json
{
  "pageSize": 10,
  "refreshRate": 15,
  "showPrimaryDelegations": true,
  "showSecondaryDelegations": false,
  "showSummary": true,
  "showFilters": true,
  "columns": [
    { "name": "processInstanceId", "title": "Process Instance", "link": "processInstance" },
    { "name": "processType", "title": "Process Type" },
    { "name": "title", "title": "Title" },
    { "name": "log", "title": "Log", "icon": "log", "link": "log" }
  ],
  "colors": {
    "S": "red",
    "A": "orange"
  },
  "notifications": {
    "defaultFrequency": "immediate",
    "primaryDelegation": true,
    "secondaryDelegation": false,
    "approval": true,
    "complete": true,
    "acknowledge": true,
    "fyi": false,
    "processTypeOverrides": {
      "Some Process": "daily"
    }
  }
}
```
* `refreshRate` is in minutes
* Valid color values include null, "aqua", "blue", "green", "orange", "pink", "purple", "red", "slate", "tan", and "white"
* Valid statuses (and their associated codes) are:

|Status   |Code |
|---------|:---:|
|Preroute |P    |
|Enroute  |R    |
|Completed|C    |
|Aborted  |A    |
|Suspended|S    |

* Valid action request types (and their associated codes) are:

|Request Type |Code |
|-------------|:---:|
|Acknowledge  |K    |
|Approve      |A    |
|Complete     |C    |
|Clear FYI    |F    |
