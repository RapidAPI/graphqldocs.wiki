---
title: 'CreateBillingPlan'
description: ''
updated: '2022-03-13T01:09:00.438Z'
group: 'BilingPlan'
breadcrumb: ['BilingPlan']
author: 'RapidAPI'
---

### createBillingPlan

Create a new billing plan for an API.
Must change the "name" variable on everyrequest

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
  "input": {
    "API": "API_b541e4cd-991e-488e-addf-bed7c1d0f936",
    "APIName": "KarinaTests",
    "API Version": "API Version_48b08a93-3f99-4771-921c-2ffecf167ea8",
    "API VersionName": "v1",
    "name": "CUSTOM-Test2",
    "price": 20,
    "isStudent": false,
    "enableBillingFeatures": [],
    "billingLimits": [
      {
        "item": "billingitem_7affe2cd-d167-4b7f-8fa9-692adb50990b",
        "unlimited": false,
        "period": "MONTHLY",
        "limitType": "soft",
        "overagePrice": 1,
        "perusagePrice": 0,
        "amount": 10000
      }
    ],
    "isPrivatePlan": true,
    "providerName": "the-official-rAPIdAPI-org-the-official-rAPIdAPI-org-default",
    "type": "MONTHLY",
    "legalDocumentId": null,
    "legalAccountId": null,
    "shouldRequestApproval": false
  }
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation createBillingPlanMutation($input: BillingPlanCreateInput!) {
  createBillingPlan(billingPlan: $input) {
    name
    slugifiedName
    id
    API
    Version
    status
    type
    visibility
    legalDocumentId
    legalAccountId
    isStudent
    hidden
    recommended
    createdAt
    shouldRequestApproval
    requestApprovalQuestion
    targetGroupId
    updatedAt
    allowedPlanDevelopersCount
    version {
      id
      name
      current
      period
      visibility
      option
      price
      rateLimit {
        enabled
        unit
        unitName
        amount
        __typename
      }
      localePrice {
        price
        symbol
        __typename
      }
      pricing
      type
      status
      createdAt
      updatedAt
      subscriptionsCount
      billingPlan: billingplan
      enableBillingFeatures: enablebillingfeatures {
        id
        billingFeature: billingfeature
        billingPlanVersion: billingplanversion
        type
        status
        note
        createdAt
        updatedAt
        __typename
      }
      billingLimits: billinglimits {
        id
        period
        amount
        unlimited
        billingPlanVersion: billingplanversion
        overagePrice: overageprice
        overageLocalePrice {
          price
          symbol
          __typename
        }
        item
        limitType
        type
        status
        createdAt
        updatedAt
        billingItem: billingitem {
          id
          name
          title
          allEndpoints
          description
          API
          Version
          type
          status
          createdAt
          updatedAt
          billingItemEndpoints: billingitemendpoints(
            pagingArgs: { limit: -1 }
          ) {
            id
            endpoint
            endpointHash
            bulk
            billingItem: billingitem
            type
            status
            createdAt
            updatedAt
            __typename
          }
          __typename
        }
        __typename
      }
      __typename
    }
    __typename
  }
}
```

</details>
