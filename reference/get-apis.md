---
title: 'Get APIs'
description: ''
updated: '2022-03-13T01:08:44.768Z'
group: 'API'
breadcrumb: ['API']
author: 'RapidAPI'
---

### get APIs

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
  "where": {
    "ownerId": "3791745"
  },
  "orderBy": {
    "fields": {
      "fieldName": "NAME",
      "by": "ASC"
    }
  },
  "pagination": {
    "first": 3
  }
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query (
  $where: APIWhereInput
  $orderBy: APIOrderByInput
  $pagination: PaginationInput
) {
  APIs(where: $where, orderBy: $orderBy, pagination: $pagination) {
    nodes {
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
    edges {
      node {
        id
      }
      cursor
    }
    pageInfo {
      hasNextPage
      hasPreviousPage
      startCursor
      endCursor
    }
  }
}
```

</details>
