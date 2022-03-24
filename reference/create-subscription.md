---
title: 'Create Subscription'
description: ''
updated: '2022-03-13T01:09:06.222Z'
group: 'Subscriptions'
breadcrumb: ['Subscriptions']
author: 'RapidAPI'
---

### Create Subscription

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
    "APIId": "53aa5971e4b0f2c975470c2c",
    "billingPlanVersionId": "billingplanversion_d39ee4bf-feaf-4b11-ab23-77d35717b4e9",
    "ownerId": 1756980
  }
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation createSubscription($input: SubscriptionCreateInput!) {
  createSubscription(input: $input) {
    id
    APIId
    status
    __typename
  }
}
```

</details>
