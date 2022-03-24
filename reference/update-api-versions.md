---
title: 'Update API Versions'
description: ''
updated: '2022-03-13T01:07:22.868Z'
group: 'API Version'
breadcrumb: ['API Version']
author: 'RapidAPI'
---

### update API Versions

#### Request

<details>
<summary>Request Headers</summary>

```text
X-RapidAPI-Key:  6176a4b1b7msh79f63eb622dd69cp1284cdjsn762fc4839b13
X-RapidAPI-Host:  rAPIdAPI-graphqlAPI.p.rAPIdAPI.xyz
Content-Type:  application/json; charset=utf-8
Cookie:  jwt_auth=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mzc5MTc0NSwibWFzaGFwZUlkIjoiNWY0NGM5YzMwOGNiMDIxMjNhODc3MWMzIiwib3JpZ2luX3NpdGUiOiJwbGF0Zm9ybS1hcGkiLCJpc05ld1VzZXIiOmZhbHNlLCJpc0F1dGhlbnRpY2F0ZWRCeVNTTyI6ZmFsc2UsImVtYWlsIjpudWxsLCJpYXQiOjE2NDcxMDQ2ODQsImV4cCI6MTY3ODY0MDY4NH0.0O6WT0z5x5CWbnDExjdca3UTWhrANZTyR3AnMS-sdyw; connect.sid=s%3AFRLLS9Tl-mDqOnaR4gsW17uQxc24CJHs.Wd2tZlhb9%2BFnZOHwsjcVQsgNJb%2F1NG6P0Ax0E3HiX8I
```

</details>

<details>
<summary>Request URL Parameters</summary>

```text
Empty URL Parameters
```

</details>

<details>
<summary>GraphQL: Variables</summary>

```json
{
  "API VersionUpdateInput": [
    {
      "API VersionId": "API Version_75405f79-c574-489c-b9b1-66625dd47c3b",
      "current": false,
      "visibility": "PUBLIC",
      "accessControl": {
        "secretParameters": {
          "name": "secret1",
          "value": "test1",
          "description": "test APIVersipn mutation"
        }
      }
    }
  ]
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation ($API VersionUpdateInput: [API VersionUpdateInput!]!) {
  updateAPI Versions(API Versions: $API VersionUpdateInput) {
    id
    API
    current
    description
    longDescription
    name
    pricing
    status
    keywords
    type
    createdAt
    updatedAt
    visibility
    APIInstance {
      id
    }
    kafkaConfiguration {
      kafkaConfiguration {
        brokers
      }
    }
    webhooks
    websiteUrl
    payloads {
      id
    }
    accessControl {
      secretParameters {
        id
      }
    }
    endpoints {
      id
    }
    groups {
      id
    }
    publicdns {
      id
    }
    billingplans {
      id
    }
    headlines {
      id
    }
    billingitems {
      id
    }
    billingitemendpoints {
      id
    }
    publicBillingPlanVersions {
      id
    }
    billingfeatures {
      id
    }
    authentication {
      id
    }
    targetGroup {
      id
    }
    targetGroupId
    transformations {
      id
    }
    versionStatus
    APISubType
    certificateRecordAssignments {
      API VersionId
    }
  }
}
```

</details>

#### Response

<details>
<summary>Response Headers</summary>

```text
Request URL: https://rAPIdAPI-graphqlAPI.p.rAPIdAPI.xyz/
Status Code:

```

</details>
