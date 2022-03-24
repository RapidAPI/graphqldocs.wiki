---
title: 'Get API'
description: ''
updated: '2022-03-13T01:08:38.849Z'
group: 'API'
breadcrumb: ['API']
author: 'RapidAPI'
---

### get API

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
  "APIId": "API_d265b573-00bc-4104-83cf-0688a98e7a84"
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query ($APIId: ID!) {
  API(id: $APIId) {
    id
    name
    title
    official
    installsAllTime
    requestTimeout
    requestSizeLimit
    installsDaily
    installsMonthly
    installsWeekly
    pricing
    type
    APIType
    currentVersion {
      id
    }
    category
    createdAt
    updatedAt
    fee
    ownerId
    proxy
    status
    description
    longDescription
    tags {
      id
    }
    thumbnail
    thumbnailSmall
    websiteUrl

    termsOfService {
      id
    }
    visibility
    owner {
      id
    }
    score {
      APIId
    }
    followers {
      id
    }
    followersCount
    subscriptionsCount
    issues {
      id
    }
    rating {
      rating
    }
    currentUserRateAPI {
      rating
    }
    slugifiedName
    redirect
    redirectLink
    categoryId
    allowedContext
    APISpotLights {
      id
    }
    patternMatch
    patternMatchAllowOtherTypes
    requestSchemaValidation
    requestSchemaValidationUnknownAttributePolicy
    gateways
    announcements {
      id
    }
    APIDevelopers {
      id
    }
    targetGroups {
      id
    }
    publishAPIPendingRequest
    saveRequestHeadersLogging
    saveRequestQueryParametersLogging
    saveRequestBodyLogging
    saveResponseHeadersLogging
    saveResponseBodyLogging
    useHttpProxy
    security {
      rAPIdAPIProxySecret
    }
    versions {
      id
    }
    headlines {
      id
    }
    endpoints {
      id
    }
    billingFeatures {
      id
    }
    billingItems {
      id
    }
    billingPlans {
      id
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
Status Code: HTTP/1.1 200 OK

Content-Type:  application/json; charset=utf-8
Access-Control-Allow-Origin:  *
Set-Cookie:  jwt_auth=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mzc5MTc0NSwibWFzaGFwZUlkIjoiNWY0NGM5YzMwOGNiMDIxMjNhODc3MWMzIiwib3JpZ2luX3NpdGUiOiJwbGF0Zm9ybS1hcGkiLCJpc05ld1VzZXIiOmZhbHNlLCJpc0F1dGhlbnRpY2F0ZWRCeVNTTyI6ZmFsc2UsImVtYWlsIjpudWxsLCJpYXQiOjE2NDYxNDUwNjQsImV4cCI6MTY3NzY4MTA2NH0.wyYaugYMgIpm2_ynt7UzaXyys9uOLgieN1t4WaxHLOo; Max-Age=31536000; Path=/; Expires=Wed, 01 Mar 2023 14:31:04 GMT; HttpOnly; Secure; SameSite=Strict
Server:  RapidAPI-1.2.8
X-Download-Options:  noopen
X-Correlation-Id:  78038476-412d-4bd5-b893-15ab4f62fcb3
X-XSS-Protection:  1; mode=block
X-RapidAPI-Region:  AWS - us-east-1
Date:  Tue, 01 Mar 2022 14:31:04 GMT
Strict-Transport-Security:  max-age=15552000; includeSubDomains
X-RapidAPI-Version:  1.2.8
Content-Length:  2123
Connection:  Close
X-Content-Type-Options:  nosniff
Etag:  W/"84b-EchOcX14+3pYXCG/yBiNEOyGqnw"
X-DNS-Prefetch-Control:  off
X-Frame-Options:  SAMEORIGIN

```

</details>

<details>
<summary>Response Body</summary>

```json
{
  "data": {
    "API": {
      "id": "API_d265b573-00bc-4104-83cf-0688a98e7a84",
      "name": "PlatformAPI V2",
      "title": "PlatformAPI V2",
      "official": null,
      "installsAllTime": 0,
      "requestTimeout": null,
      "requestSizeLimit": null,
      "installsDaily": 0,
      "installsMonthly": 0,
      "installsWeekly": 0,
      "pricing": "FREE",
      "type": "API",
      "APIType": "http",
      "currentVersion": {
        "id": "API Version_de9842d6-4d7e-4222-b3dc-de5eb4ffe5b8"
      },
      "category": "Data",
      "createdAt": "1633871010598",
      "updatedAt": "1635794033770",
      "fee": null,
      "ownerId": 3791745,
      "proxy": true,
      "status": "ACTIVE",
      "description": "PlatformAPI V2",
      "longDescription": "",
      "tags": [],
      "thumbnail": "https://rAPIdAPI-stage-APIs.s3.amazonaws.com/a8e9a0a0-ec95-48ae-a4cf-c99eadb6a37d.png",
      "thumbnailSmall": "https://rAPIdAPI-stage-APIs.s3.amazonaws.com/9057a2ee-daf5-4dea-8aa0-3ed43d980fd3.png",
      "websiteUrl": "",
      "termsOfService": null,
      "visibility": "PUBLIC",
      "owner": {
        "id": "3791745"
      },
      "score": null,
      "followers": [],
      "followersCount": 0,
      "subscriptionsCount": 1,
      "issues": [],
      "rating": {
        "rating": 0
      },
      "currentUserRateAPI": {
        "rating": 0
      },
      "slugifiedName": "platformAPI-v2",
      "redirect": null,
      "redirectLink": null,
      "categoryId": "category_a56464e8-9662-4004-91bd-2e2a570eb1e8",
      "allowedContext": [],
      "APISpotLights": [],
      "patternMatch": false,
      "patternMatchAllowOtherTypes": false,
      "requestSchemaValidation": false,
      "requestSchemaValidationUnknownAttributePolicy": null,
      "gateways": null,
      "announcements": [],
      "APIDevelopers": [
        {
          "id": "APIdeveloper_9d3e7a52-4cb5-4838-9d55-a7d096c1cc04"
        }
      ],
      "targetGroups": [
        {
          "id": "targetgroup_12e7bb3c-507a-46dc-8698-0432f6180ef7"
        }
      ],
      "publishAPIPendingRequest": false,
      "saveRequestHeadersLogging": true,
      "saveRequestQueryParametersLogging": true,
      "saveRequestBodyLogging": true,
      "saveResponseHeadersLogging": true,
      "saveResponseBodyLogging": true,
      "useHttpProxy": false,
      "security": {
        "rAPIdAPIProxySecret": "77b6bd00-29ca-11ec-9dd1-055b98716b04"
      },
      "versions": [
        {
          "id": "API Version_de9842d6-4d7e-4222-b3dc-de5eb4ffe5b8"
        }
      ],
      "headlines": [],
      "endpoints": [
        {
          "id": "APIendpoint_66036150-d09b-4a38-97c3-d01551b61a41"
        }
      ],
      "billingFeatures": [],
      "billingItems": [
        {
          "id": "billingitem_b7e84581-5544-4cd7-852a-7abffdb70874"
        }
      ],
      "billingPlans": [
        {
          "id": "billingplan_8901d214-bb88-44e5-a3ab-d75fc381880e"
        }
      ]
    }
  }
}
```

</details>
